---
date: 2026-12-28T22:05:00+07:00
title: "Validation"
group: MongoDB
sorts: 64
terms: database
owner: Agesti Rahmi Gusmita
description: "Penjelasan Validation dalam bahasa Indonesia beserta contoh kode"
---

## General

MongoDB secara bawaan tidak memaksa struktur dokumen. **Schema validation** menambahkan aturan dengan `$jsonSchema` agar dokumen dalam koleksi konsisten.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Validation |
| Kelompok | MongoDB |
| Fitur utama | `validator`, `$jsonSchema`, `required`, `bsonType` |
| Sumber | W3Schools |

## Example

### code snipet 1

Koleksi posts

```js
db.createCollection("posts", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["title", "body"],
    properties: {
      title: { bsonType: "string" },
      body: { bsonType: "string" },
      likes: { bsonType: "int" },
      tags: { bsonType: "array", items: { bsonType: "string" } }
    }
  } }
})
```

### code snipet 2

Batas angka

```js
db.createCollection("students", {
  validator: { $jsonSchema: {
    properties: { nilai: { bsonType: "int", minimum: 0, maximum: 100 } }
  } }
})
```

### code snipet 3

Pilihan terbatas

```js
db.createCollection("orders", {
  validator: { $jsonSchema: {
    properties: { status: { enum: ["baru", "dikirim", "selesai"] } }
  } }
})
```

### code snipet 4

Menambah aturan ke koleksi lama

```js
db.runCommand({
  collMod: "users",
  validator: { $jsonSchema: { required: ["email"] } },
  validationLevel: "moderate"
})
```

### code snipet 5

Hanya memberi peringatan

```js
db.runCommand({
  collMod: "users",
  validationAction: "warn"
})
```

## Security and Privacy

Validasi di database melengkapi, bukan menggantikan, validasi di aplikasi.

## Technical Summary

Aturan diperiksa saat insert dan update.

## Spesifications
Memakai sebagian standar JSON Schema.

## Compability
| Teknologi | Keterangan |
|---|---|
| mongosh | Didukung |
| Atlas | Aturan bisa diatur lewat antarmuka |
| Node.js Driver | Error validasi bisa ditangkap dengan `try/catch` |

## Reference

- W3Schools. (n.d.). *MongoDB schema validation*. https://www.w3schools.com/mongodb/mongodb_schema_validation.php
