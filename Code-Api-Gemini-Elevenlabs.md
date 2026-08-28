```<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;

class ElevenLabsApiController extends Controller
{
    /**
     * Entry point utama untuk API Transcribe
     */
    public function transcribe(Request $request)
    {
        $request->validate([
            'target_module' => 'required|string',
            'jawaban_benar' => 'required'
        ]);

        // 1. Ambil pengaturan dari Cache/Database
        $settings = Cache::rememberForever('app_settings', function () {
            return DB::table('settings')->pluck('value', 'key')->toArray();
        });

        $opsiAi = $settings['opsi_ai'] ?? 'gemini';

        // 2. Arahkan proses berdasarkan pilihan AI di pengaturan
        if ($opsiAi === 'evenlabs') {
            return $this->processElevenLabs($request, $settings['evenlabs_apikey'] ?? null);
        } else {
            return $this->processGemini($request, $settings['gemini_apikey'] ?? null);
        }
    }

    /* =========================================================================
       FUNGSI PRIVATE - ELEVENLABS
       ========================================================================= */

    /**
     * Menangani alur proses untuk ElevenLabs API
     */
    private function processElevenLabs(Request $request, $apiKey)
    {
        if (empty($apiKey)) {
            return response()->json(['success' => false, 'message' => 'API Key ElevenLabs belum diatur.'], 400);
        }

        try {
            $targetModule = $request->target_module;
            $moduleConfig = $this->getModuleConfig($targetModule);
            $audioFile = $request->file('audio');

            // 1. Kirim file biner ke ElevenLabs
            $response = Http::withHeaders([
                'xi-api-key' => $apiKey,
            ])->attach(
                'file', file_get_contents($audioFile->getRealPath()), $audioFile->getClientOriginalName()
            )->post('https://api.elevenlabs.io/v1/speech-to-text', [
                'model_id' => 'scribe_v2',
                'timestamps_granularity' => $moduleConfig['words'],
                'language_code' => 'id'
            ]);

            if (!$response->successful()) {
                throw new \Exception('API Error: ' . $response->body());
            }

            $transcribedText = $response->json()['text'] ?? '';
            
            // 2. Format ulang input jawaban benar (JSON string atau Array)
            $validAnswers = $this->parseValidAnswers($request->jawaban_benar);

            // 3. Evaluasi kecocokan teks menggunakan helper
            $evaluation = $this->evaluateElevenLabsMatch($transcribedText, $validAnswers, $targetModule);

            return response()->json([
                'success' => true,
                'data' => [
                    'isMatch' => $evaluation['isMatch'],
                    'confidence' => $evaluation['isMatch'] ? 1.0 : 0.2,
                    'normalizedSpoken' => $evaluation['normalizedSpoken'],
                    'targetLetter' => implode(', ', $validAnswers),
                    'reason' => $evaluation['reason'],
                    'raw_transcription' => $transcribedText
                ]
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Terjadi kesalahan saat memproses suara (ElevenLabs).',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    /**
     * Evaluasi tingkat kecocokan teks (Levenshtein, Typo, dsb) khusus ElevenLabs
     */
    private function evaluateElevenLabsMatch($transcribedText, array $validAnswers, $targetModule)
    {
        $rawCleanWithSpace = strtoupper(trim(preg_replace('/[^a-zA-Z0-9\s]/', '', $transcribedText)));
        $rawCleanNoSpace = strtoupper(preg_replace('/[^a-zA-Z0-9]/', '', $transcribedText));

        $isMatch = false;
        $reason = "Ucapan tidak sesuai dengan target.";

        foreach ($validAnswers as $answer) {
            $upperTargetWithSpace = strtoupper(trim(preg_replace('/[^a-zA-Z0-9\s]/', '', $answer)));
            $upperTargetNoSpace = strtoupper(preg_replace('/[^a-zA-Z0-9]/', '', $answer));
            $lenTarget = strlen($upperTargetNoSpace);

            // LOGIKA 1: Modul Huruf Tunggal
            if (in_array($targetModule, ['LNF', 'ISF'])) {
                $validForms = $this->getPhoneticVariations($upperTargetNoSpace);
                
                // Cek variasi pelafalan fonetik
                foreach ($validForms as $form) {
                    if ($rawCleanNoSpace === $form || str_contains($rawCleanNoSpace, $form)) {
                        $isMatch = true;
                        $reason = "Ucapan cocok (variasi pelafalan).";
                        break 2; 
                    }
                }

                // Cek persis
                if ($rawCleanNoSpace === $upperTargetNoSpace) {
                    $isMatch = true;
                    $reason = "Ucapan cocok persis dengan target!";
                    break;
                }
            } 
            // LOGIKA 2: Modul Pengejaan (PSF)
            elseif ($targetModule == 'PSF') {
                if ($rawCleanNoSpace === $upperTargetNoSpace) {
                    $isMatch = true;
                    $reason = "Ucapan cocok persis dengan target!";
                    break;
                }
                
                if ($lenTarget >= 3 && levenshtein($upperTargetNoSpace, $rawCleanNoSpace) <= 2) {
                    $isMatch = true;
                    $reason = "Ucapan hampir cocok (toleransi ejaan 2 huruf).";
                    break;
                }
            } 
            // LOGIKA 3: Modul Kata & Kalimat
            else {
                if (str_contains($rawCleanWithSpace, $upperTargetWithSpace) || $rawCleanWithSpace === $upperTargetWithSpace) {
                    $isMatch = true;
                    $reason = "Kalimat cocok persis atau bagian dari target!";
                    break;
                } 
                
                similar_text($rawCleanWithSpace, $upperTargetWithSpace, $percent);
                if ($percent >= 95) {
                    $isMatch = true;
                    $reason = "Akurasi kalimat sangat tinggi (>95%).";
                    break;
                }

                if ($lenTarget >= 3) {
                    $maxTolerance = ceil(strlen($upperTargetWithSpace) * 0.15); // Toleransi 15% typo
                    if (levenshtein($upperTargetWithSpace, $rawCleanWithSpace) <= $maxTolerance) {
                        $isMatch = true;
                        $reason = "Ucapan hampir cocok (toleransi typo 15%).";
                        break;
                    }
                }
            }
        }

        return [
            'isMatch' => $isMatch,
            'reason' => $reason,
            'normalizedSpoken' => $rawCleanWithSpace
        ];
    }

    /* =========================================================================
       FUNGSI PRIVATE - GEMINI
       ========================================================================= */

    /**
     * Menangani alur proses untuk Gemini API
     */
    private function processGemini(Request $request, $apiKey)
    {
        if (empty($apiKey)) {
            return response()->json(['success' => false, 'message' => 'API Key Gemini belum diatur.'], 400);
        }

        try {
            $targetModule = $request->target_module;
            $moduleConfig = $this->getModuleConfig($targetModule);
            
            // 1. Siapkan data file ke Base64
            $audioFile = $request->file('audio');
            $base64Audio = base64_encode(file_get_contents($audioFile->getRealPath()));
            $mimeType = $audioFile->getMimeType();

            // 2. Siapkan teks target dan prompt
            $jawabanBenar = $this->parseValidAnswers($request->jawaban_benar);
            $jawabanString = implode(' atau ', $jawabanBenar);
            $promptText = "Dengarkan audio ini dengan saksama. Modul yang diuji adalah {$targetModule} yaitu {$moduleConfig['keyterm']}. Apakah anak tersebut mengucapkan '{$jawabanString}'? Jawab dengan true atau false beserta alasannya di reason serta transcribe hasil audio di transcribe.";

            // 3. Request ke Gemini
            $response = Http::retry(3, 2000, throw: false)->timeout(60)
                ->withHeaders(['Content-Type' => 'application/json'])
                ->post("https://generativelanguage.googleapis.com/v1beta/models/gemini-3.6-flash:generateContent?key={$apiKey}", [
                    'system_instruction' => [
                        'parts' => [
                            ['text' => 'Anda adalah pakar analisis fonetik. Analisis audio dan kembalikan respon format JSON. Jika akurasi > 80% kembalikan result true, jika di bawahnya false.']
                        ]
                    ],
                    'contents' => [
                        [
                            'parts' => [
                                ['text' => $promptText],
                                [
                                    'inline_data' => [
                                        'mime_type' => $mimeType,
                                        'data' => $base64Audio
                                    ]
                                ]
                            ],
                        ],
                    ],
                    'generationConfig' => [
                        'response_mime_type' => 'application/json',
                        'response_schema' => [
                            'type' => 'OBJECT',
                            'properties' => [
                                'result' => ['type' => 'BOOLEAN', 'description' => 'true or false'],
                                'reason' => ['type' => 'STRING', 'description' => 'Tingkat akurasi dan alasan'],
                                'transcribe' => ['type' => 'STRING', 'description' => 'hasil transcribe audio']
                            ],
                            'required' => ['result', 'reason', 'transcribe']
                        ],
                    ],
                ]);

            if ($response->failed()) {
                return response()->json(['success' => false, 'message' => 'Gemini Tidak Merespon.'], 400);
            }

            // 4. Parsing response Gemini
            $resultData = json_decode($response->json()['candidates'][0]['content']['parts'][0]['text'] ?? '{}', true);

            $isMatch = $resultData['result'] ?? false;
            $reason = $resultData['reason'] ?? '';
            $hasilTranscribe = $resultData['transcribe'] ?? '';
            $rawCleanWithSpace = strtoupper(trim(preg_replace('/[^a-zA-Z0-9\s]/', '', $hasilTranscribe)));

            return response()->json([
                'success' => true,
                'data' => [
                    'isMatch' => $isMatch,
                    'confidence' => $isMatch ? 1.0 : 0.2,
                    'normalizedSpoken' => $rawCleanWithSpace,
                    'targetLetter' => implode(', ', $jawabanBenar),
                    'reason' => $reason,
                    'raw_transcription' => $hasilTranscribe
                ]
            ], 200);

        } catch (\Exception $e) {
            return response()->json([
                'success' => false,
                'message' => 'Terjadi kesalahan memproses di server Gemini.',
                'error' => $e->getMessage()
            ], 500);
        }
    }

    /* =========================================================================
       FUNGSI HELPER GLOBAL
       ========================================================================= */

    /**
     * Memetakan konfigurasi modul berdasarkan kode modul (PSF, LNF, dll)
     */
    private function getModuleConfig($targetModule)
    {
        $configs = [
            'PSF' => ['words' => 'character', 'keyterm' => 'anak mengeja kata'],
            'LNF' => ['words' => 'word', 'keyterm' => 'anak mengucapkan hanya 1 huruf'],
            'ISF' => ['words' => 'word', 'keyterm' => 'anak menjawab hanya 1 huruf depan'],
            'NWF' => ['words' => 'word', 'keyterm' => 'anak membaca 1 kata'],
            'SKK' => ['words' => 'word', 'keyterm' => 'anak merangkai kata menjadi 1 kalimat'],
            'CERITA' => ['words' => 'word', 'keyterm' => 'anak mengucapkan kalimat pendek atau cerita pendek'],
            'MENYIMAK' => ['words' => 'word', 'keyterm' => 'menjawab pertanyaan lisan cerita pendek'],
        ];

        return $configs[$targetModule] ?? ['words' => 'word', 'keyterm' => ''];
    }

    /**
     * Mengembalikan kamus variasi ejaan fonetik huruf
     */
    private function getPhoneticVariations($letter)
    {
        $variations = [
            'A' => ['A', 'AH', 'EY', 'EI'],
            'B' => ['B', 'BE', 'BEH', 'BI'],
            'C' => ['C', 'CE', 'CEH', 'SE', 'SEH'],
            'D' => ['D', 'DE', 'DEH', 'DI'],
            'E' => ['E', 'I', 'IE', 'EE'],
            'F' => ['F', 'EF', 'EP', 'FE'],
            'G' => ['G', 'GE', 'JI', 'GEE', 'JE'],
            'H' => ['H', 'HA', 'AH', 'EC', 'ASH'],
            'I' => ['I', 'AI', 'EYE', 'IE'],
            'J' => ['J', 'JE', 'JEH', 'JI', 'JAY'],
            'K' => ['K', 'KA', 'KE', 'KEH'],
            'L' => ['L', 'EL', 'LE'],
            'M' => ['M', 'EM', 'ME'],
            'N' => ['N', 'EN', 'NE'],
            'O' => ['O', 'OH', 'OU'],
            'P' => ['P', 'PE', 'PEH', 'PEE', 'PI'],
            'Q' => ['Q', 'KI', 'KIU', 'QI', 'KYU', 'KUE'],
            'R' => ['R', 'ER', 'AR', 'RE'],
            'S' => ['S', 'ES', 'SE'],
            'T' => ['T', 'TE', 'TEH', 'TI'],
            'U' => ['U', 'YOU', 'YU', 'EU'],
            'V' => ['V', 'VE', 'VI', 'FI', 'FE'],
            'W' => ['W', 'WE', 'DABELYU', 'DOBELVE'],
            'X' => ['X', 'EKS', 'EX', 'XI'],
            'Y' => ['Y', 'WAI', 'YAI', 'YE', 'WE'],
            'Z' => ['Z', 'ZET', 'ZED', 'JI', 'ZI']
        ];

        return $variations[$letter] ?? [$letter];
    }

    /**
     * Memastikan input jawaban benar selalu dalam format Array
     */
    private function parseValidAnswers($input)
    {
        if (is_array($input)) return $input;
        
        $decoded = json_decode($input, true);
        return is_array($decoded) ? $decoded : [$input];
    }
}