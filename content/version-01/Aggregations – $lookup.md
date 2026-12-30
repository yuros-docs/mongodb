---
date: 2026-12-28T22:05:00+07:00
title: "Aggregations – $lookup"
group: MongoDB
sorts: 61
terms:database
owner: Agesti Rahmi Gusmita
description: "Penjelasan Aggregations – $lookup dalam bahasa Indonesia beserta contoh kode"
---

## General

`$lookup` **menggabungkan dokumen dari dua koleksi** dalam database yang sama (*left outer join*). Dokumen utama tetap muncul walaupun tidak ada pasangannya.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Aggregations – $lookup |
| Kelompok | MongoDB |
| Fitur utama | `from`, `localField`, `foreignField`, `as` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Komentar dengan data film

```js
db.comments.aggregate([
  { $lookup: { from: "movies", localField: "movie_id", foreignField: "_id", as: "movie_details" } },
  { $limit: 1 }
])
```

### Code snippet 2: Pesanan dengan pelanggan

```js
db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId", foreignField: "_id", as: "pelanggan" } }
])
```

### Code snippet 3: Meratakan hasil

```js
db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId", foreignField: "_id", as: "pelanggan" } },
  { $unwind: "$pelanggan" }
])
```

### Code snippet 4: Lookup dengan pipeline

```js
db.movies.aggregate([
  { $lookup: {
      from: "comments", localField: "_id", foreignField: "movie_id",
      pipeline: [ { $sort: { date: -1 } }, { $limit: 3 } ],
      as: "komentarTerbaru"
  } }
])
```

### Code snippet 5: Data tanpa pasangan

```js
db.customers.aggregate([
  { $lookup: { from: "orders", localField: "_id", foreignField: "customerId", as: "pesanan" } },
  { $match: { pesanan: { $size: 0 } } }
])
```

## Security and Privacy

Pilih field yang ditampilkan agar data pribadi dari koleksi lain tidak ikut keluar.

## Technical Summary

Buat index pada `foreignField` agar join lebih cepat.

## Specifications

Hasil gabungan selalu berupa array.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| mongosh | Bisa dijalankan langsung |
| MongoDB Atlas | Didukung |
| Node.js Driver | Lewat `collection.aggregate()` |

## Reference  

- W3Schools. (n.d.). *MongoDB aggregation $lookup*. https://www.w3schools.com/mongodb/mongodb_aggregations_lookup.php
