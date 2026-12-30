---
date: 2026-12-28 22:05:00 +0700
title: "Aggregations – $addFields"
group: MongoDB
sorts: 59
terms: database 
owner: Agesti Rahmi Gusmita
description: "Penjelasan Aggregations – $addFields dalam bahasa Indonesia beserta contoh kode"
---

## General

`$addFields` menambahkan **field baru** pada dokumen hasil pipeline tanpa menghapus field yang sudah ada. Data asli di koleksi tidak berubah.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Aggregations – $addFields |
| Kelompok | MongoDB |
| Fitur utama | `$addFields`, expression (`$avg`, `$multiply`, `$concat`, `$cond`) |
| Sumber | W3Schools |

## Example

### Code snippet 1: Rata-rata nilai

```js
db.restaurants.aggregate([
  { $addFields: { avgGrade: { $avg: "$grades.score" } } },
  { $project: { name: 1, avgGrade: 1 } },
  { $limit: 5 }
])
```

### Code snippet 2: Perkalian dua field

```js
db.sales.aggregate([
  { $addFields: { total: { $multiply: ["$harga", "$jumlah"] } } }
])
```

### Code snippet 3: Menggabungkan teks

```js
db.users.aggregate([
  { $addFields: { namaLengkap: { $concat: ["$namaDepan", " ", "$namaBelakang"] } } }
])
```

### Code snippet 4: Field bersyarat

```js
db.students.aggregate([
  { $addFields: { status: { $cond: [ { $gte: ["$nilai", 75] }, "lulus", "remedial" ] } } }
])
```

### Code snippet 5: Menghitung isi array

```js
db.movies.aggregate([
  { $addFields: { jumlahGenre: { $size: { $ifNull: ["$genres", []] } } } }
])
```

## Security and Privacy

Field turunan tetap bisa membocorkan data sensitif. Saring hasil dengan `$project`.

## Technical Summary

Field dihitung saat query dijalankan.

## Specifications

Bentuk: `{ $addFields: { <field>: <expression> } }`. Nama lain: `$set`.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| mongosh | Bisa dijalankan langsung |
| MongoDB Atlas | Didukung |
| Node.js Driver | Lewat `collection.aggregate()` |

## Reference

- W3Schools. (n.d.). *MongoDB aggregation $addFields*. https://www.w3schools.com/mongodb/mongodb_aggregations_addFields.php
