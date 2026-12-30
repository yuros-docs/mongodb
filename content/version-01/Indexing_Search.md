---
date: 2026-12-28T22:05:00+07:00
title: "Indexing/Search"
group: MongoDB
sorts: 63
terms: database
owner: Agesti Rahmi Gusmita
description: "Penjelasan Indexing/Search dalam bahasa Indonesia beserta contoh kode"
---

## General

**Index** mempercepat pencarian data. **Atlas Search** adalah pencarian teks penuh di MongoDB Atlas (berbasis Apache Lucene) yang dijalankan lewat tahap `$search`. Search index dibuat dari dashboard Atlas pada tab Search. Jika diberi nama `default`, namanya tidak perlu disebut di query.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Indexing/Search |
| Kelompok | MongoDB |
| Fitur utama | search index, `$search`, `createIndex` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Pencarian teks dengan $search

```js
db.movies.aggregate([
  { $search: { index: "default", text: { query: "star wars", path: "title" } } },
  { $project: { title: 1, year: 1 } }
])
```

### Code snippet 2: Toleransi salah ketik

```js
db.movies.aggregate([
  { $search: { text: { query: "avengrs", path: "title", fuzzy: { maxEdits: 1 } } } }
])
```

### Code snippet 3: Index satu field

```js
db.movies.createIndex({ year: 1 })
```

### Code snippet 4: Index gabungan

```js
db.movies.createIndex({ genres: 1, year: -1 })
```

### Code snippet 5: Text index bawaan

```js
db.articles.createIndex({ judul: "text" })
db.articles.find({ $text: { $search: "mongodb" } })
```

## Security and Privacy

Batasi field yang diindeks untuk pencarian dan ditampilkan ke pengguna.

## Technical Summary

`$search` harus menjadi tahap pertama. Index mempercepat baca tetapi menambah beban tulis.

## Specifications

`$search` memakai search index, berbeda dengan index biasa.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| MongoDB Atlas | Mendukung `$search` |
| mongosh | Untuk membuat dan menguji index |
| Node.js Driver | Didukung |

## Reference

- W3Schools. (n.d.). *MongoDB indexing & search*. https://www.w3schools.com/mongodb/mongodb_indexing_search.php

