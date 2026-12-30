---
date: 2026-12-28T22:05:00+07:00
title: "Aggregations – $out"
group: MongoDB
sorts: 62
terms: database
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Aggregations – $out dalam bahasa Indonesia beserta contoh kode"
---

## General

`$out` **menyimpan hasil pipeline ke sebuah koleksi**. Tahap ini harus berada paling akhir.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Aggregations – $out |
| Kelompok | MongoDB |
| Fitur utama | `$out` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Kelompok properti

```js
db.listingsAndReviews.aggregate([
  { $group: {
      _id: "$property_type",
      properties: { $push: { name: "$name", accommodates: "$accommodates", price: "$price" } }
  } },
  { $out: "properties_by_type" }
])
```

### Code snippet 2: Menyimpan data tersaring

```js
db.movies.aggregate([
  { $match: { year: 1999 } },
  { $out: "film_1999" }
])
```

### Code snippet 3: Menyimpan rekap

```js
db.sales.aggregate([
  { $group: { _id: "$produk", total: { $sum: "$jumlah" } } },
  { $out: "rekap_penjualan" }
])
```

### Code snippet 4: Ke database lain

```js
db.sales.aggregate([
  { $out: { db: "arsip", coll: "sales_2026" } }
])
```

### Code snippet 5: Membuat salinan tanpa field rahasia

```js
db.users.aggregate([
  { $project: { password: 0 } },
  { $out: "users_publik" }
])
```

## Security and Privacy

`$out` **mengganti isi koleksi tujuan** jika sudah ada. Cek nama koleksi sebelum menjalankan.

## Technical Summary

Menulis hasil ke disk sebagai koleksi.

## Specifications

Bentuk: `{ $out: "koleksi" }` atau `{ $out: { db, coll } }`.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| mongosh | Bisa dijalankan langsung |
| MongoDB Atlas | Didukung |
| Node.js Driver | Lewat `collection.aggregate()` |

## Reference

- W3Schools. (n.d.). *MongoDB aggregation $out*. https://www.w3schools.com/mongodb/mongodb_aggregations_out.php
