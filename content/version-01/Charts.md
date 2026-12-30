---
date: 2026-12-28T22:05:00+07:00
title: "Charts"
group: MongoDB
sorts: 68
terms: database 
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Charts dalam bahasa Indonesia beserta contoh kode"
---

## General

**MongoDB Charts** adalah alat visualisasi data MongoDB. Buka tab Charts di Atlas, buat dashboard, pilih koleksi sebagai sumber data, lalu seret field ke sumbu grafik. Charts umumnya dipakai tanpa kode. Snippet berikut adalah query pendukung dan contoh menyematkan grafik.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Charts |
| Kelompok | MongoDB |
| Fitur utama | dashboard, data source, sumbu X/Y, agregasi |
| Sumber | W3Schools |

## Example

### Code snippet 1: Data jumlah film per tahun

```js
db.movies.aggregate([
  { $group: { _id: "$year", jumlah: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```

### Code snippet 2: Data film per genre

```js
db.movies.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", jumlah: { $sum: 1 } } },
  { $sort: { jumlah: -1 } }
])
```

### Code snippet 3: Data rata-rata rating

```js
db.movies.aggregate([
  { $match: { "imdb.rating": { $type: "number" } } },
  { $group: { _id: "$year", rataRating: { $avg: "$imdb.rating" } } }
])
```

### Code snippet 4: Menyematkan grafik

```js
import ChartsEmbedSDK from "@mongodb-js/charts-embed-dom";

const sdk = new ChartsEmbedSDK({ baseUrl: "<BASE_URL>" });
const chart = sdk.createChart({ chartId: "<CHART_ID>" });
await chart.render(document.getElementById("grafik"));
```

### Code snippet 5: Memfilter grafik tersemat

```js
await chart.setFilter({ year: { $gte: 2000 } });
await chart.refresh();
```

## Security and Privacy

Atur izin sebelum membagikan atau menyematkan dashboard.

## Technical Summary

Grafik dibuat dari data koleksi. Contoh: sumbu jumlah memakai agregasi COUNT.

## Specifications

Layanan di MongoDB Atlas.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| MongoDB Atlas | Didukung |
| Aplikasi web | Lewat Embedding SDK |
| Koleksi MongoDB | Sebagai sumber data |

## Reference

- W3Schools. (n.d.). *MongoDB charts*. https://www.w3schools.com/mongodb/mongodb_charts.php
