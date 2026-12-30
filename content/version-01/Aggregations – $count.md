---
date: 2026-12-28T22:05:00+07:00
title: "Aggregations – $count"
group: MongoDB
sorts: 60
terms: database 
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Aggregations – $count dalam bahasa Indonesia beserta contoh kode"
---

## General

`$count` **menghitung jumlah dokumen** yang masuk dari tahap sebelumnya. Hasilnya satu dokumen berisi field dengan nama yang kita tentukan.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Aggregations – $count |
| Kelompok | MongoDB |
| Fitur utama | `$count`, biasanya setelah `$match` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Menghitung restoran Chinese

```js
db.restaurants.aggregate([
  { $match: { cuisine: "Chinese" } },
  { $count: "totalChinese" }
])
```

### Code snippet 2: Menghitung semua dokumen

```js
db.movies.aggregate([
  { $count: "totalFilm" }
])
```

### Code snippet 3: Menghitung dengan rentang

```js
db.movies.aggregate([
  { $match: { year: { $gte: 2010 } } },
  { $count: "filmBaru" }
])
```

### Code snippet 4: Menghitung jumlah kelompok

```js
db.restaurants.aggregate([
  { $group: { _id: "$cuisine" } },
  { $count: "jumlahJenisMasakan" }
])
```

### Code snippet 5: Menghitung isi array

```js
db.movies.aggregate([
  { $unwind: "$genres" },
  { $match: { genres: "Drama" } },
  { $count: "totalDrama" }
])
```

## Security and Privacy

Jumlah data juga bisa termasuk informasi sensitif, jadi batasi aksesnya.

## Technical Summary

Jika tidak ada dokumen yang masuk, `$count` tidak mengeluarkan dokumen apa pun.

## Specifications

Bentuk: `{ $count: "namaField" }`.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| mongosh | Bisa dijalankan langsung |
| MongoDB Atlas | Didukung |
| Node.js Driver | Lewat `collection.aggregate()` |

## Reference

- W3Schools. (n.d.). *MongoDB aggregation $count*. https://www.w3schools.com/mongodb/mongodb_aggregations_count.php

