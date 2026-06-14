# MSIM4401 - Tugas Praktikum 03

# Aplikasi Mobile Daftar Cryptocurrency Menggunakan Ionic Vue

## Deskripsi Tugas

Membuat aplikasi mobile menggunakan **Ionic Framework dengan Vue.js** yang menampilkan daftar cryptocurrency dari API online berikut:

```
https://api.coinlore.net/api/tickers/
```

Data yang harus ditampilkan:

* Rank
* Name
* Symbol
* Price USD

---

# Persiapan

## 1. Install Node.js

Download Node.js versi LTS dari:

https://nodejs.org

Pastikan instalasi berhasil.

Cek versi:

```bash
node -v
npm -v
```

Contoh output:

```
v22.x.x
10.x.x
```

---

## 2. Install Ionic CLI

Install Ionic CLI secara global.

```bash
npm install -g @ionic/cli
```

Cek instalasi:

```bash
ionic --version
```

---

## 3. Install Visual Studio Code

Download:

https://code.visualstudio.com

Disarankan menginstall extension:

* Vue Language Features (Volar)
* ESLint
* Prettier
* Ionic Snippets

---

## 4. Membuat Project Ionic Vue

Jalankan:

```bash
ionic start crypto-app blank --type vue
```

Masuk ke folder project:

```bash
cd crypto-app
```

---

## 5. Menjalankan Project

```bash
ionic serve
```

Browser akan terbuka pada:

```
http://localhost:8100
```


---
