# E-Voting Ketua OSIS

Aplikasi pemilihan ketua OSIS (static web app). Dibuild dan dipublikasikan ke GitHub Pages lewat GitHub Actions.

## Akun admin awal
- Username: `admin`
- Password: `Admin#2026`

Ganti segera di menu Pengaturan setelah login pertama. Karena nilai awal ada di kode sumber, jangan andalkan password bawaan.

## Deploy
1. Buat repo di GitHub, lalu push seluruh isi folder ini ke branch `main`.
2. Buka Settings > Pages > Build and deployment > Source: pilih **GitHub Actions**.
3. Push ke `main` akan menjalankan workflow `Build dan Deploy E-Voting OSIS`. Alamat situs muncul di tab Actions.

## Struktur
- `src/index.html` : seluruh aplikasi (HTML, CSS, JS)
- `.github/workflows/deploy.yml` : pipeline build dan deploy

## Catatan
Data tersimpan di localStorage browser perangkat yang dipakai, jadi cocok untuk satu perangkat di bilik suara.
