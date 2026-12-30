---
date: 2026-12-28T22:05:00+07:00
title: "Aggregations – $match"
group: MongoDB
sorts: 58
terms: database 
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Aggregations – $match dalam bahasa Indonesia beserta contoh kode"
---

## General

`$match` adalah tahap (*stage*) pada aggregation pipeline untuk **menyaring dokumen**, mirip `find()`. Hanya dokumen yang memenuhi syarat yang diteruskan ke tahap berikutnya. Sebaiknya `$match` diletakkan di awal pipeline agar tahap selanjutnya memproses lebih sedikit data.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Aggregations – $match |
| Kelompok | MongoDB |
| Fitur utama | `$match`, operator query (`$gt`, `$in`, `$or`, `$expr`) |
| Sumber | W3Schools |

## Example

### Code snippet 1: Filter satu nilai

```js
db.listingsAndReviews.aggregate([
  { $match: { property_type: "House" } },
  { $limit: 2 },
  { $project: { name: 1, bedrooms: 1, price: 1 } }
])
```

### Code snippet 2: Perbandingan angka

```js
db.movies.aggregate([
  { $match: { year: { $gte: 2000, $lt: 2010 } } }
])
```

### Code snippet 3: Banyak pilihan dengan $in

```js
db.restaurants.aggregate([
  { $match: { cuisine: { $in: ["Chinese", "Indian"] } } }
])
```

### Code snippet 4: Kondisi $or

```js
db.movies.aggregate([
  { $match: { $or: [ { year: 1999 }, { "imdb.rating": { $gt: 9 } } ] } }
])
```

### Code snippet 5: Membandingkan dua field

```js
db.sales.aggregate([
  { $match: { $expr: { $gt: ["$terjual", "$target"] } } }
])
```

## Security and Privacy

Jangan memasukkan input pengguna mentah ke filter, karena bisa terjadi NoSQL injection. Validasi tipe datanya.

## Technical Summary

Dokumen disaring berdasarkan query. `$match` di awal pipeline bisa memanfaatkan index.

## Specifications

Bentuk: `{ $match: { <query> } }`.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| mongosh | Bisa dijalankan langsung |
| MongoDB Atlas | Didukung |
| Node.js Driver | Lewat `collection.aggregate()` |

## Reference

- W3Schools. (n.d.). *MongoDB aggregation $match*. https://www.w3schools.com/mongodb/mongodb_aggregations_match.php
