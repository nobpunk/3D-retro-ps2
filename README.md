# 3D-retro-ps2

[English](#english) · [Contoh hasil / Sample output](#sample-output) · [MIT](LICENSE)

Buat prompt gambar bergaya gim PS2 tahun 2000-an. Karakter punya siluet membulat, latar memakai geometri sederhana, dan tekstur terlihat seperti dilukis. Cahaya terang membentuk halo di sekitar objek, sementara subjek utama tetap tajam.

Skill ini menulis **prompt bahasa Inggris** dengan penjelasan dalam bahasa yang Anda gunakan. Salin hasilnya ke generator gambar pilihan Anda. Anda bisa mulai dari satu kalimat tanpa gambar, akun layanan tertentu, atau kunci API tambahan.

## Instalasi di Codex

1. Ekstrak ZIP. Berkas `.skill` berisi folder yang sama dan bisa dibuka sebagai ZIP. Jika folder hasil unduhan bernama `3D-retro-ps2-main`, ubah namanya menjadi `3d-retro-ps2`.
2. Salin seluruh folder ke **salah satu** lokasi berikut. Jika sudah ada versi pribadi, simpan cadangannya sebelum mengganti folder.

   | Cakupan | Lokasi akhir |
   | --- | --- |
   | Satu proyek | `.agents/skills/3d-retro-ps2/SKILL.md` di dalam proyek |
   | Semua proyek di Windows | `%USERPROFILE%\.agents\skills\3d-retro-ps2\SKILL.md` |
   | Semua proyek di macOS atau Linux | `~/.agents/skills/3d-retro-ps2/SKILL.md` |

3. Pastikan folder `references` dan `agents` berada di sebelah `SKILL.md`. Panggil `$3d-retro-ps2`. Jika belum muncul, mulai ulang Codex. Lihat [panduan skill Codex](https://developers.openai.com/codex/skills/).

## Coba langsung

```text
$3d-retro-ps2 Buat banner 3:1. Kapal feri oranye kecil di danau saat senja ungu. Tanpa blur.
```

```text
$3d-retro-ps2 Buat PFP berang-berang hijau toska dengan syal kuning. Ekspresinya tenang.
```

Untuk membuat seri, sertakan tampak seluruh badan karakter atau deskripsi yang ingin dipertahankan. Konfirmasi **Kunci Karakter** sekali, lalu minta adegan berikutnya di percakapan yang sama. Anda juga bisa menyimpan kartu itu dan menempelkannya ke percakapan baru. Gambar gaya bersifat opsional dan dapat dilampirkan sendiri.

## English

3D-retro-ps2 writes copy-ready English image prompts for PS2-era illustrations, meme panels, banners and avatars. It keeps recurring subjects consistent while varying the shot. The default look pairs smooth mid-poly characters with painted low-poly environments, strong bloom, distant haze and blurred edges.

Extract the ZIP. Rename the GitHub download folder from `3D-retro-ps2-main` to `3d-retro-ps2` if needed. Place the entire `3d-retro-ps2` folder inside your project's `.agents/skills/` or your home directory's `.agents/skills/`. Pick one location. Keep [SKILL.md](SKILL.md), `agents/` and `references/` together. Restart Codex if the skill does not appear. See the [Codex skills guide](https://developers.openai.com/codex/skills/).

```text
$3d-retro-ps2 Write a 3:1 banner prompt for a small orange ferry on a lake at purple dusk. Keep the background sharp.
```

Paste the returned prompt into your image generator. For a series, approve a character card once and reuse it across shots. You can supply your own design and style images separately. No bundled images or model-specific credentials are required.

## Sample output

A 3:1 banner using only a written description. The ferry stays on the right, leaving space for a profile photo and title.

```text
Ultra-wide 3:1 banner. An in-game cutscene screenshot from a late-generation 2005 PlayStation 2 open-world game built on the RenderWare engine, captured at high internal resolution on a PC emulator. A wide in-game camera looks across a quiet lake from just above a wooden landing.

A small orange ferry rests in the right third, fully inside the middle horizontal band. Its square cream cabin has three dark windows, a short blue exhaust pipe and a chipped orange railing. A thin painted line of foam hugs the hull. Keep the lower left clear with only open water and the upper left open for a title.

Low-poly islands recede into violet haze. A golden sun sits near the middle of the horizon. Thin veils of peach and lilac mist cross a painted sky that grades from dark indigo-violet overhead through rose pink to glowing orange at the horizon.

Genuine early-2000s console graphics. Simple hard-edged models use matte painted textures with baked shading. Repeating blue ripples carry a broken stripe of painted gold across the lake. Baked vertex lighting from the low sun rims the left edge of the ferry in amber and leaves its near side deep violet. Strong bloom spreads from the sun and bright railing. A fine rainbow fringe stays in the corners. Keep the landing, ferry and island silhouettes sharply defined across the entire frame.

Avoid: centered ferry, text, logos, watermark, HUD, dense puffy clouds, washed-out purple, daylight blue sky, lens flare rings, depth of field, background blur, motion blur, bokeh, speed lines, light streaks, glossy plastic, photorealistic water, ray-traced reflections, modern high-poly assets.
```

## Contributing

Start with [the main workflow](SKILL.md). Focus changes on [characters](references/characters.md), [image inputs](references/images.md) or [style variants](references/variants.md) as needed. Include a short request and the resulting prompt in a pull request. Check a text-only scene, a recurring character and a no-blur banner. Use original examples and keep personal files out of submissions.

## License

[MIT License](LICENSE) · Copyright © 2026 3D-retro-ps2 contributors.
