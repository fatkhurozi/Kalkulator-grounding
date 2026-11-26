# Kalkulator Penurunan Nilai Tahanan Pentanahan pada SUTT/SUTET menggunakan Grounding Langsung

Kalkulator web satu file (HTML + JavaScript, tanpa dependensi) untuk mengestimasi
parameter surja tower transmisi, induktansi kabel A3CS, tegangan induktif dan
resistif, serta margin terhadap BIL isolator, sebelum dan sesudah penurunan
tahanan pentanahan.

Penulis: Muhammad Fatkhurozi — Teknik Elektro, Universitas Widya Kartika

## Fitur
- Radius ekuivalen tower R dan impedansi surja Zt
- Induktansi tower Lt, induktansi A3CS, dan induktansi paralel Leq
- Tegangan induktif (tower, A3CS, ekuivalen) untuk variasi arus petir
- Tegangan resistif dan total, sebelum dan sesudah grounding
- Arus ambang BIL dan margin BIL per arus petir
- Salin hasil tabel ke clipboard

## Rumus
```
R    = (r1·h1 + r2·h + r3·h2) / h
Zt   = 60 · ln[cot(½ · atan(R/h))]
Lt   = Zt · h / vt
LA3CS= L' · panjang
Leq  = Lt · LA3CS / (Lt + LA3CS)
VL   = L · (I / waktu muka)
VR   = I · Rg
Vtotal = VR + VL
```

## Cara pakai
Buka `index.html` di browser (klik dua kali), ubah parameter, lalu tekan **Hitung / Perbarui**.

## Hosting dengan nginx
Lihat `nginx.conf.example`. Salin `index.html` ke `/var/www/kalkulator/`.

## Batasan model
Perhitungan paralel mengabaikan induktansi mutual serta efek rambatan dan refleksi
gelombang. Hasil adalah estimasi awal, bukan verifikasi koordinasi isolasi.

## Lisensi
MIT untuk kode (lihat `LICENSE`). Logo UWIKA dan Teknik Elektro dikecualikan dan
tetap milik institusi masing-masing.
