# VoxelMorph AI Studio

Studio web untuk mengubah foto menjadi enam gaya animasi dan merender video sinematik Full HD. Semuanya ada di satu berkas `index.html`, tanpa proses build.

## Cara pakai

Buka `index.html` di Chrome atau Edge terbaru.

## Fitur

- **Photo Studio**: Minecraft Voxel, Anime Ghibli, Kartun 3D, Pixel Art 16-bit, Claymation, dan Cyberpunk Neon. Diproses di GPU perangkat lewat WebGL2.
- **Video Sequencer**: 16:9, 9:16, dan 1:1, durasi 4 sampai 10 detik, 30 atau 60 fps, dengan musik prosedural.
- **Galeri Lokal**: hasil disimpan di IndexedDB browser.
- **Mode AI opsional**: memakai Gemini dengan API key sendiri. Tanpa key, foto tidak dikirim ke mana pun.

## Mode render video

- **Presisi** (bawaan): setiap frame dikodekan berurutan, sehingga tidak ada frame yang terlewat.
- **Real-time**: direkam sambil diputar dengan MediaRecorder. Frame bisa terlewat di perangkat lambat.

Pintasan: `Space` untuk putar atau jeda, `R` untuk reset.
