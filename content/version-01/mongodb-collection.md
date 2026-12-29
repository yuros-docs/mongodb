---
date: 28 december 2026
title: "Collection"
group: "MongoDB"
sorts: 1
terms: "programing"
owner: Annisa Putri
description: "Cara membuat collection di MongoDB"
---

## General
Ada 2 cara membuat collection. Pertama, memakai method createCollection(). Kedua, saat memasukkan data (insert); collection dibuat jika belum ada. Collection belum benar-benar terbentuk sampai ada isinya.

## Attribute
- `createCollection()` : membuat collection
- `insertOne()` : memasukkan satu document

## Example

###  code snipet 1
```js
db.createCollection("posts")
```

###  code snipet 2
```js
db.posts.insertOne(object)
```

###  code snipet 3

```js
db.createCollection("users")
```

###  code snipet 4

```js
db.createCollection("comments")
```

###  code snipet 5

```js
db.categories.insertOne({ name: "News" })
```

## Security and Privacy
Batasi siapa yang boleh membuat collection dan memasukkan data.

## Technical Summary
Collection adalah wadah document di dalam database MongoDB.

## Spesifications
Dijalankan lewat mongosh.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Sesuai contoh |
| Node.js | Lewat driver MongoDB |

## Reference
- W3Schools. (n.d.). *MongoDB mongosh create collection*. https://www.w3schools.com/mongodb/mongodb_mongosh_create_collection.php
