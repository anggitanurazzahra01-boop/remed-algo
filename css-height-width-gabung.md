---
date: 2026-12-27 20:32:00 +0700
title: CSS Height, Width, dan Min/Max
group: 3-C
sorts: 8
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi properti CSS untuk mengatur tinggi dan lebar elemen, termasuk batas minimum dan maksimum
---
 
## General
 
`height` dan `width` dipakai buat mengatur tinggi dan lebar elemen. Ukuran ini cuma untuk area isi (*content*), belum termasuk `padding`, `border`, dan `margin`.
 
Bayangkan elemen itu kotak. Bagian paling dalam adalah isi, dikelilingi `padding`, lalu `border`, dan paling luar `margin`. Secara bawaan, `width` dan `height` cuma mengukur bagian isinya.
 
Nilainya bisa `auto` (bawaan), ukuran panjang seperti `px` atau `cm`, persentase dari elemen pembungkus, `initial`, atau `inherit`. Misalnya `height: 200px` dan `width: 50%` membuat elemen setinggi 200 piksel dan selebar setengah pembungkusnya.
 
`min-width`, `max-width`, `min-height`, dan `max-height` dipakai buat memberi batas paling kecil dan paling besar pada ukuran elemen, supaya tampilannya tetap enak di berbagai ukuran layar.
 
Gampangnya, `max` itu batas atas dan `min` itu batas bawah. Elemen boleh membesar atau mengecil, asal tidak melewati batas tersebut.
 
`max-width` mencegah elemen lebih lebar dari batas yang ditentukan. Ini berguna waktu jendela browser lebih kecil dari elemen, karena `width` biasa bisa memunculkan *scrollbar* ke samping, sedangkan `max-width` membuat elemen ikut mengecil.
 
## Attribute
 
| Properti | Kegunaan | Nilai bawaan |
|---|---|---|
| `height` | Mengatur tinggi | `auto` |
| `width` | Mengatur lebar | `auto` |
| `min-height` | Tinggi paling kecil | `auto` |
| `min-width` | Lebar paling kecil | `auto` |
| `max-height` | Tinggi paling besar | `none` |
| `max-width` | Lebar paling besar | `none` |
 
Nilai yang bisa dipakai:
 
| Nilai | Arti |
|---|---|
| `auto` | Browser yang menghitung ukurannya |
| `none` | Tidak ada batas (untuk `max-width` dan `max-height`) |
| Panjang (`px`, `em`, `cm`) | Ukuran tertentu |
| `%` | Persentase dari elemen pembungkusnya |
| `initial` | Kembali ke nilai bawaan |
| `inherit` | Mengikuti elemen induk |
 
## Example
 
### Code snippet 1
 
Mengatur tinggi dalam `px` dan lebar dalam persen.
 
```css
div {
  height: 200px;
  width: 50%;
  background-color: powderblue;
}
```
 
### Code snippet 2
 
Mengatur tinggi dan lebar yang tetap.
 
```css
div {
  height: 100px;
  width: 500px;
  background-color: powderblue;
}
```
 
### Code snippet 3
 
Bedanya `max-width` dan `width`. Kalau layar lebih sempit dari 500px, `.div1` ikut mengecil, sedangkan `.div2` tetap 500px sehingga muncul *scrollbar* ke samping.
 
```css
.div1 {
  max-width: 500px;
  background-color: powderblue;
}
 
.div2 {
  width: 500px;
  background-color: powderblue;
}
```
 
### Code snippet 4
 
Lebarnya penuh, tapi tidak akan lebih dari 900px.
 
```css
div {
  width: 100%;
  max-width: 900px;
  background-color: powderblue;
}
```
 
### Code snippet 5
 
Memberi batas minimum dan maksimum sekaligus. Gambar juga dibuat supaya tidak keluar dari pembungkusnya.
 
```css
.box {
  min-width: 200px;
  max-width: 600px;
  min-height: 100px;
  max-height: 300px;
  overflow: auto;
}
 
img {
  max-width: 100%;
  height: auto;
}
```
 
## Security and Privacy
 
jadi Properti ukuran ini tidak mengolah data pengguna. Yang perlu diperhatikan menyembunyikan elemen dengan ukuran `0` bukan cara mengamankan informasi, karena isinya masih bisa dilihat dari kode halaman.
 
## Technical Summary
 
Kalau `width` lebih besar dari `max-width`, yang dipakai `max-width`. Kalau `min-width` lebih besar dari `max-width`, yang menang `min-width`. Aturan yang sama berlaku untuk tinggi.
 
Tinggi dalam persen biasanya baru berfungsi kalau tinggi elemen induknya sudah ditentukan. Kalau mau `padding` dan `border` ikut dihitung, pakai `box-sizing: border-box`.
 
## Specifications
 
Properti ukuran diatur dalam CSS Box Sizing Module yang dikelola W3C.
 
## Compatibility
 
| Browser | Mendukung | Catatan |
|---|---|---|
| Chrome | Ya | Semua properti di atas |
| Edge | Ya | Semua properti di atas |
| Firefox | Ya | Semua properti di atas |
| Safari | Ya | Semua properti di atas |
| Opera | Ya | Semua properti di atas |
 
## Reference
 
- Mozilla. (n.d.). *width*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/width
- W3Schools. (n.d.-a). *CSS height and width*. https://www.w3schools.com/css/css_dimension.asp
- W3Schools. (n.d.-b). *CSS min/max height and width*. https://www.w3schools.com/css/css_height_width_min_max.asp
 
