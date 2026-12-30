---
date: 2026-12-28T22:05:00+07:00
title: "Node.js Driver"
group: MongoDB
sorts: 67
terms: database
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Node.js Driver dalam bahasa Indonesia beserta contoh kode"
---

## General

**Node.js Driver** adalah paket npm `mongodb` untuk menghubungkan aplikasi Node.js ke MongoDB. Pasang dengan `npm install mongodb`, ambil connection string dari Atlas, lalu jalankan `node index.js`.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Node.js Driver |
| Kelompok | MongoDB |
| Fitur utama | `MongoClient`, `db()`, `collection()`, `async/await` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Koneksi dan findOne

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);

async function run() {
  try {
    const movies = client.db("sample_mflix").collection("movies");
    console.log(await movies.findOne());
  } finally {
    await client.close();
  }
}
run().catch(console.error);
```

### Code snippet 2: Mencari banyak data

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);

async function run() {
  try {
    const movies = client.db("sample_mflix").collection("movies");
    const hasil = await movies.find({ year: 1999 }).limit(5).toArray();
    console.log(hasil);
  } finally {
    await client.close();
  }
}
run().catch(console.error);
```

### Code snippet 3: Menambah data

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);

async function run() {
  try {
    const movies = client.db("sample_mflix").collection("movies");
    const r = await movies.insertOne({ title: "Film Baru", year: 2026 });
    console.log(r.insertedId);
  } finally {
    await client.close();
  }
}
run().catch(console.error);
```

### Code snippet 4: Mengubah data

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);

async function run() {
  try {
    const movies = client.db("sample_mflix").collection("movies");
    await movies.updateOne({ title: "Film Baru" }, { $set: { year: 2027 } });
  } finally {
    await client.close();
  }
}
run().catch(console.error);
```

### Code snippet 5: Menghapus data

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);

async function run() {
  try {
    const movies = client.db("sample_mflix").collection("movies");
    await movies.deleteOne({ title: "Film Baru" });
  } finally {
    await client.close();
  }
}
run().catch(console.error);
```

## Security and Privacy

Simpan connection string di environment variable dan batasi hak akses user database.

## Technical Summary

Operasi bersifat asynchronous. Tutup koneksi dengan `client.close()` pada skrip sekali jalan.

## Specifications

Memerlukan Node.js dan paket `mongodb`.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Node.js | Didukung |
| TypeScript | Tipe sudah disertakan dalam paket |
| Express | Bisa digabung |

## Reference

- W3Schools. (n.d.). *MongoDB Node.js database interaction*. https://www.w3schools.com/mongodb/mongodb_nodejs_connect_database.php

