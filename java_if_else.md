---
date: 2026-12-27 09:42:00 +0700
title: Java If...Else
group: 3-C
sorts: 6
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi percabangan di Java, mulai dari if, else dan sampai contoh pemakaiannya
---
 
## General
 
`if...else` dipakai buat menentukan kode mana yang dijalankan dan mana yang dilewati. Syaratnya harus menghasilkan `true` atau `false`. Gampangnya begini: kalau hujan, bawa payung. Kalau tidak, ya tidak usah.
 
Alurnya begini: program mengecek syarat di dalam kurung. Kalau `true`, isi kurung kurawal dijalankan. Kalau `false`, isinya dilompati dan program lanjut ke baris setelahnya.
 
Dengan `else`, selalu ada satu dari dua blok yang jalan, tidak mungkin dua-duanya. Cocok untuk pilihan seperti lulus atau tidak lulus.
 
Bayangkan seperti menyaring satu per satu. Syarat pertama dicek dulu, kalau tidak cocok baru lanjut ke syarat berikutnya. `else` di akhir jadi jalan terakhir kalau semuanya tidak cocok.
 
Disebut *ternary* karena ada tiga bagian: syarat, nilai kalau benar, dan nilai kalau salah. Tanda `?` memisahkan syarat, tanda `:` memisahkan dua pilihan nilainya.
 
Contohnya cek umur dulu, baru cek kewarganegaraan. Kalau umurnya belum cukup, pengecekan kedua tidak perlu dilakukan sama sekali.
 
Jadi beberapa syarat bisa diperiksa dalam satu `if`, tidak perlu bikin `if` bertumpuk. Contohnya boleh akses kalau sudah login dan punya hak.
 
Contohnya dipakai buat cek kode pintu, menentukan angka positif atau negatif, cek umur pemilih, angka genap atau ganjil, suhu, dan hak akses sistem.
 
Syarat di `if` bisa berupa perbandingan seperti `x > y` atau variabel `boolean` seperti `isLightOn`. Kata `if` harus huruf kecil. Kalau isinya cuma satu baris, kurung kurawal boleh tidak ditulis, tapi baris berikutnya tidak ikut `if`, jadi lebih aman selalu pakai kurung.
 
Bentuknya `if (syarat) { ... } else { ... }`. Blok `if` jalan kalau syaratnya `true`, dan blok `else` jalan kalau `false`. Misalnya kalau `time` lebih kecil dari 18 dicetak "Good day", selain itu "Good evening".
 
Bentuknya `if`, lalu satu atau beberapa `else if`, lalu `else`. Misalnya ucapan salam bisa dibagi tiga: sebelum jam 12 "Good morning", sebelum jam 18 "Good day", dan selebihnya "Good evening".
 
Bentuknya `variabel = (syarat) ? nilaiJikaTrue : nilaiJikaFalse;`. Ini bisa menggantikan `if...else` sederhana yang beberapa baris jadi satu baris. Hasilnya juga bisa langsung dicetak di `System.out.println()`.
 
Bentuknya `if` luar yang di dalamnya ada `if` lagi. Contoh di dunia nyata, seseorang bisa memilih kalau umurnya cukup dan dia warga negara. `if` dalam juga boleh punya `else` sendiri.
 
Ada tiga operatornya: `&&` (AND), `||` (OR), dan `!` (NOT). Ketiganya bisa dipakai di `if`, `else if`, dan digabung pakai tanda kurung, misalnya untuk mengatur siapa saja yang boleh masuk ke sebuah sistem.
 
Di sini `if`, `else if`, dan `else` dipakai untuk masalah sehari-hari. Intinya sama: tentukan dulu syaratnya, lalu tentukan apa yang dilakukan kalau syarat itu benar atau salah.
 
## Attribute
 
| Bagian | Kegunaan |
|---|---|
| `if` | Dijalankan kalau syarat `true` |
| `else` | Dijalankan kalau syarat `if` `false` |
| `else if` | Mengecek syarat baru kalau syarat sebelumnya `false` |
| `? :` | Versi singkat `if...else` (*ternary operator*) |
| `&&`, `\|\|`, `!` | Menggabungkan atau membalik syarat |
 
Syarat biasanya dibuat pakai `<`, `<=`, `>`, `>=`, `==`, atau `!=`.
 
## Example
 
### Code snippet 1: if
 
Kode di dalam kurung kurawal jalan kalau syaratnya benar.
 
```java
int x = 20;
int y = 18;
 
if (x > y) {
  System.out.println("x is greater than y");
}
```
 
Kurung kurawal boleh tidak ditulis kalau isinya satu baris, tapi lebih aman tetap ditulis. Tanpa kurung, cuma baris pertama yang ikut `if`.
 
### Code snippet 2: else
 
`else` tidak punya syarat sendiri. Jalan kalau syarat `if` salah.
 
```java
int time = 20;
 
if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Output: Good evening.
```
 
### Code snippet 3: else if
 
Dipakai kalau pilihannya lebih dari dua.
 
```java
int time = 16;
 
if (time < 12) {
  System.out.println("Good morning.");
} else if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Output: Good day.
```
 
### Code snippet 4: Short Hand If...Else
 
Bisa ditulis satu baris, cocok untuk pilihan yang sederhana.
 
```java
int time = 20;
String result = (time < 18) ? "Good day." : "Good evening.";
System.out.println(result); // Good evening.
```
 
### Code snippet 5: Nested If
 
`if` di dalam `if`. Syarat kedua baru dicek kalau syarat pertama benar.
 
```java
int age = 20;
boolean isCitizen = true;
 
if (age >= 18) {
  System.out.println("Old enough to vote.");
 
  if (isCitizen) {
    System.out.println("And you are a citizen, so you can vote!");
  } else {
    System.out.println("But you must be a citizen to vote.");
  }
} else {
  System.out.println("Not old enough to vote.");
}
```
 
## Security and Privacy
 
Percabangan sering dipakai buat cek login atau hak akses, jadi syaratnya harus teliti. Kode rahasia, misalnya PIN pintu, jangan ditulis langsung di program. Input dari user juga dicek dulu.
 
## Technical Summary
 
Kata `if` harus huruf kecil, kalau `If` atau `IF` akan error. Jangan taruh titik koma setelah `if (syarat)`. Dalam rangkaian `else if`, cuma blok pertama yang syaratnya benar yang dijalankan. Kalau `if` terlalu bertumpuk, kodenya jadi susah dibaca.
 
## Specifications
 
Aturan `if`, `if...else`, dan operator `? :` ada di Java Language Specification. Untuk banyak pilihan dari satu nilai, bisa juga pakai `switch`.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- Oracle. (n.d.). *The if-then and if-then-else statements*. The Java Tutorials. https://docs.oracle.com/javase/tutorial/java/nutsandbolts/if.html
- W3Schools. (n.d.-a). *Java else if*. https://www.w3schools.com/java/java_conditions_elseif.asp
- W3Schools. (n.d.-b). *Java if ... else*. https://www.w3schools.com/java/java_conditions.asp
- W3Schools. (n.d.-c). *Java nested if*. https://www.w3schools.com/java/java_conditions_nested.asp
- W3Schools. (n.d.-d). *Java short hand if...else (ternary operator)*. https://www.w3schools.com/java/java_conditions_shorthand.asp
 
