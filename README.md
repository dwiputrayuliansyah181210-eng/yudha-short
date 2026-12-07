# Yudha & Jam Malam — Short 3D (1080x1920, 30fps, ±61 detik)

Cara render (butuh Node 18+ dan internet untuk `npm install` + font Poppins):

    npm install
    npm run studio     # pratinjau
    npm run render     # hasil: out/final-short.mp4

Isi:
- public/voiceover.mp3  -> suara asli ElevenLabs
- public/mix.mp3        -> voiceover + 40 sound effect (dipakai di video)
- src/mouth.ts          -> envelope suara per frame untuk lip-sync mulut
- src/timeline.ts       -> batas adegan & siapa yang berbicara (Yudha / polisi / kepala sekolah)

Kalau render 3D lambat/gagal di mesin tanpa GPU, coba ganti `--gl=angle` jadi `--gl=swangle` di package.json.
