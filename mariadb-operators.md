---
date: 2026-12-28 01:03:00 +0700
title: mariadb-operators
group: mariadb
sorts: 1
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator di MariaDB, mulai dari aritmetika sampai l
---
 
## General
 
jadi Operator itu dipakai buat menghitung, memberi nilai, membandingkan, dan menggabungkan kondisi di query. Di sini aku bahas operator aritmetika, *assignment*, perbandingan, logika, dan urutan pengerjaannya (*operator precedence*).
 
Hitungan bisa dilakukan pada angka langsung maupun pada kolom, misalnya `price * quantity` untuk mendapat total harga.
 
Variabel user diawali tanda `@` dan berguna buat menyimpan nilai sementara yang dipakai lagi di query berikutnya.
 
Misalnya `price > 10` cuma menampilkan barang yang harganya di atas 10. Baris yang hasil perbandingannya `0` atau `NULL` tidak ikut tampil.
 
Di MariaDB, angka `0` dianggap salah dan angka selain `0` dianggap benar. `NULL` artinya nilainya tidak diketahui.
 
Mirip aturan matematika, perkalian dikerjakan sebelum penjumlahan. Kalau urutannya tidak diperhatikan, hasil query bisa beda dari yang dimaksud.
 
Ada `+` untuk tambah, `-` untuk kurang atau tanda negatif, `*` untuk kali, `/` untuk bagi, dan `%` untuk sisa bagi. Pembagian dengan nol menghasilkan `NULL`.
 
Ada dua operatornya, `:=` dan `=`. `:=` selalu berarti memberi nilai, sedangkan `=` baru memberi nilai kalau dipakai di `SET` atau klausa `SET` pada `UPDATE` dan `INSERT`.
 
Operatornya mencakup `=`, `!=`, `<`, `>`, `<=`, `>=`, `<=>`, `BETWEEN`, `IN`, dan `IS`. Ada juga fungsi seperti `COALESCE`, `GREATEST`, dan `LEAST`.
 
Ada `AND` (`&&`), `OR` (`||`), `NOT` (`!`), dan `XOR`. `XOR` bernilai benar kalau jumlah nilai yang benar ganjil, dan hasilnya `NULL` kalau salah satu nilainya `NULL`.
 
Urutan teratas diisi `INTERVAL`, lalu `COLLATE`, operator unary, perkalian dan pembagian, penjumlahan dan pengurangan, perbandingan, baru `NOT`, `AND`, `XOR`, `OR`, dan terakhir *assignment*. Tanda kurung bisa dipakai buat mengubah urutan itu.
 
## Attribute
 
### Arithmetic Operators
 
| Operator | Kegunaan |
|---|---|
| `+` | Penjumlahan |
| `-` | Pengurangan atau tanda negatif |
| `*` | Perkalian |
| `/` | Pembagian |
| `%`, `MOD` | Sisa bagi |
 
### Assignment Operators
 
| Operator | Kegunaan |
|---|---|
| `:=` | Memberi nilai ke variabel, bisa di konteks apa saja untuk variabel user |
| `=` | Memberi nilai di `SET` dan klausa `SET` pada `UPDATE` atau `INSERT`; di tempat lain jadi perbandingan |
 
### Comparison Operators
 
| Operator | Kegunaan |
|---|---|
| `=`, `!=`, `<>` | Sama atau tidak sama |
| `<`, `>`, `<=`, `>=` | Lebih kecil atau lebih besar |
| `<=>` | Sama dengan yang aman untuk `NULL` |
| `BETWEEN`, `NOT BETWEEN` | Cek rentang |
| `IN`, `NOT IN` | Cek daftar nilai |
| `IS`, `IS NOT`, `IS NULL`, `IS NOT NULL` | Cek nilai tertentu atau `NULL` |
 
Di bagian ini juga ada fungsi `COALESCE`, `GREATEST`, `LEAST`, `INTERVAL`, dan `ISNULL`.
 
### Logical Operators
 
| Operator | Kegunaan |
|---|---|
| `AND`, `&&` | Semua harus benar |
| `OR`, `\|\|` | Cukup salah satu benar |
| `NOT`, `!` | Membalik hasil |
| `XOR` | Benar kalau jumlah nilai yang benar ganjil |
 
### Operator Precedence
 
Urutan dari yang paling tinggi ke paling rendah (satu baris berarti setingkat).
 
| Urutan | Operator |
|---|---|
| 1 | `INTERVAL` |
| 2 | `COLLATE` |
| 3 | `BINARY`, `!`, `-` (unary), `~` |
| 4 | `\|\|` (gabung teks) |
| 5 | `^` |
| 6 | `*`, `/`, `DIV`, `%`, `MOD` |
| 7 | `-`, `+` |
| 8 | `<<`, `>>` |
| 9 | `&` |
| 10 | `\|` |
| 11 | `LIKE`, `REGEXP`, `IN` |
| 12 | `BETWEEN` |
| 13 | `=`, `<=>`, `>=`, `>`, `<=`, `<`, `<>`, `!=`, `IS` |
| 14 | `NOT` |
| 15 | `&&`, `AND` |
| 16 | `XOR` |
| 17 | `\|\|` (OR), `OR` |
| 18 | `=` (assignment), `:=` |
 
## Example
 
### Code snippet 1: Arithmetic Operators
 
```sql
SELECT 10 + 3; -- 13
 
SELECT 10 - 3; -- 7
SELECT -(5);   -- -5
 
SELECT 10 * 3; -- 30
 
SELECT 10 / 4; -- 2.5000
SELECT 10 / 0; -- NULL
 
SELECT 10 % 3;    -- 1
SELECT MOD(10, 3); -- 1
```
 
### Code snippet 2: Assignment Operators
 
```sql
SET @harga = 5000;
SELECT @harga; -- 5000
 
SELECT @jumlah := 3; -- 3
 
SET @x = 1;
SELECT @x = 2; -- 0
 
UPDATE products
SET price = 20
WHERE product_id = 1;
 
INSERT INTO products
SET product_name = 'Buku', price = 15;
```
 
### Code snippet 3: Comparison Operators
 
```sql
SELECT 5 = 5;  -- 1
SELECT 5 != 3; -- 1
 
SELECT 5 > 3;  -- 1
SELECT 5 <= 3; -- 0
 
SELECT NULL = NULL;   -- NULL
SELECT NULL <=> NULL; -- 1
SELECT NULL IS NULL;  -- 1
 
SELECT 5 BETWEEN 1 AND 10; -- 1
SELECT 'b' IN ('a', 'b');  -- 1
 
SELECT product_name
FROM products
WHERE price >= 10 AND price <= 20;
```
 
### Code snippet 4: Logical Operators
 
```sql
SELECT 1 AND 1;    -- 1
SELECT 1 AND 0;    -- 0
SELECT 1 AND NULL; -- NULL
 
SELECT 1 OR 0;    -- 1
SELECT 0 OR NULL; -- NULL
 
SELECT NOT 1;    -- 0
SELECT NOT 0;    -- 1
SELECT NOT NULL; -- NULL
 
SELECT 1 XOR 0; -- 1
SELECT 1 XOR 1; -- 0
 
SELECT *
FROM products
WHERE (category_id = 1 OR category_id = 2)
  AND price < 20;
```
 
### Code snippet 5: Operator Precedence
 
```sql
SELECT 1 + 2 * 3; -- 7
 
SELECT (1 + 2) * 3; -- 9
 
SELECT 1 OR 0 AND 0;   -- 1
SELECT (1 OR 0) AND 0; -- 0
 
SELECT 10 > 5 AND 3 < 1; -- 0
 
SELECT FALSE AND log_error();
SELECT TRUE OR log_error();
```
 
## Security and Privacy
 
Input dari user jangan disambung langsung ke query, pakai *prepared statement* supaya aman dari SQL injection. Cek `WHERE` sebelum menjalankan `UPDATE`, dan pakai tanda kurung kalau menggabungkan `AND` dengan `OR`.
 
## Technical Summary
 
Hitungan bilangan bulat untuk `+`, `-`, dan `*` memakai presisi `BIGINT`. Jumlah angka desimal hasil pembagian diatur oleh `div_precision_increment`.
 
`:=` beda dengan `=` karena selalu berarti memberi nilai.
 
`= NULL` tidak akan pernah benar, jadi pakai `IS NULL`. Perbandingan teks mengikuti *collation*.
 
`||` jadi penggabung teks kalau `sql_mode` `PIPES_AS_CONCAT` aktif.
 
Posisi `||` tergantung `sql_mode` `PIPES_AS_CONCAT`. Kalau `HIGH_NOT_PRECEDENCE` aktif, `NOT` setingkat dengan `!`. *Short-circuit* tidak berlaku untuk `NULL AND x()`.
 
## Specifications
 
Aturannya mengikuti dokumentasi MariaDB Server, bagian SQL Structure, Operators.
 
## Compatibility
 
| Database | Mendukung | Catatan |
|---|---|---|
| MariaDB | Ya | Perilaku sesuai penjelasan di atas |
| MySQL | Sebagian besar | Operator dasarnya sama; `&&`, `\|\|`, `!`, dan memberi nilai variabel di dalam ekspresi sudah *deprecated* |
 
## Reference
 
- MariaDB. (n.d.-a). *Arithmetic Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/arithmetic-operators
- MariaDB. (n.d.-b). *Assignment Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/assignment-operators
- MariaDB. (n.d.-c). *Comparison Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/comparison-operators
- MariaDB. (n.d.-d). *Logical Operators*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/logical-operators
- MariaDB. (n.d.-e). *Operator Precedence*. MariaDB Documentation. https://mariadb.com/docs/server/reference/sql-structure/operators/operator-precedence
 
