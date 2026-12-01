# Aturan pemilik fork: push otomatis ke main

Repo ini adalah fork pribadi `rimsskuy/ECC` (upstream: `affaan-m/ECC`). Pemilik fork meminta
setiap suntingan Claude di repo ini langsung masuk ke GitHub tanpa ditanya dulu.

Di akhir setiap tugas yang mengubah berkas di repo ini:

1. Jalankan pemeriksaan yang sesuai dengan yang disunting. Minimal:
   `node scripts/ci/check-unicode-safety.js`, `node scripts/ci/validate-no-personal-paths.js`,
   ditambah validator jenis berkasnya (`validate-agents.js` untuk `agents/`,
   `validate-skills.js` untuk `skills/`, `validate-commands.js` untuk `commands/`,
   `validate-rules.js` untuk `rules/`, `validate-hooks.js` untuk `hooks/`).
   Kalau kode JS ikut berubah, jalankan juga tesnya (`ECC_TEST_ONLY=<pola> node tests/run-all.js`).
   **Kalau ada yang gagal: jangan push.** Perbaiki, atau laporkan ke pengguna dan biarkan belum
   di-commit.
2. Pastikan tidak ada rahasia, token, atau path pribadi yang ikut.
3. Commit dengan pesan bergaya conventional commit (`feat:`, `fix:`, `docs:`, `chore:`; lihat
   `commitlint.config.js`), lalu push langsung ke **`main`** (`git push origin HEAD:main`).
   Izin push ke `main` ini berlaku tetap untuk fork ini; tidak perlu branch `claude/...` atau PR.
   Kalau push ditolak karena `main` di remote sudah maju: `git pull --rebase origin main`,
   ulangi pemeriksaan, lalu push.
4. Laporkan singkat ke pengguna: hash commit dan apa yang berubah.

Tidak berlaku untuk: membuat PR ke upstream `affaan-m/ECC` (itu tetap hanya kalau diminta), dan
menyinkronkan fork dari upstream (itu keputusan pemilik).
