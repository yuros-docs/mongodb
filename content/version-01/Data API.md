---
date: 2026-12-28 22:05:00 +0700
title: "Data API"
group: MongoDB
sorts: 65
terms: programming
owner: Agesti Rahmi Gusmita
description: "Penjelasan Data API dalam bahasa Indonesia beserta contoh kode"
---

## General

**Data API** dulu dipakai untuk membaca dan mengubah data MongoDB Atlas lewat request HTTPS tanpa driver. Diaktifkan dari dashboard Atlas dan memakai API key.

> **Penting:** Data API sudah **dihentikan sejak 30 September 2025**. Snippet 1–4 hanya untuk memahami materi dan tidak bisa dijalankan lagi. Penggantinya, misalnya, driver MongoDB di server sendiri seperti Snippet 5.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Data API |
| Kelompok | MongoDB |
| Fitur utama | HTTPS `POST`, header `api-key`, `dataSource`, `database`, `collection` |
| Sumber | W3Schools |

## Example

### Code snippet 1: findOne (historis)

```bash
curl --location --request POST "https://data.mongodb-api.com/app/<APP_ID>/endpoint/data/v1/action/findOne" \
  --header "Content-Type: application/json" \
  --header "api-key: $API_KEY" \
  --data-raw '{
    "dataSource": "Cluster0",
    "database": "sample_mflix",
    "collection": "movies",
    "projection": { "title": 1 }
  }'
```

### Code snippet 2: insertOne (historis)

```bash
curl --location --request POST "https://data.mongodb-api.com/app/<APP_ID>/endpoint/data/v1/action/insertOne" \
  --header "Content-Type: application/json" \
  --header "api-key: $API_KEY" \
  --data-raw '{
    "dataSource": "Cluster0",
    "database": "sample_mflix",
    "collection": "movies",
    "document": { "title": "Film Baru" }
  }'
```

### Code snippet 3: updateOne (historis)

```bash
curl --location --request POST "https://data.mongodb-api.com/app/<APP_ID>/endpoint/data/v1/action/updateOne" \
  --header "Content-Type: application/json" \
  --header "api-key: $API_KEY" \
  --data-raw '{
    "dataSource": "Cluster0",
    "database": "sample_mflix",
    "collection": "movies",
    "filter": { "title": "Film Baru" },
    "update": { "$set": { "year": 2026 } }
  }'
```

### Code snippet 4: deleteOne (historis)

```bash
curl --location --request POST "https://data.mongodb-api.com/app/<APP_ID>/endpoint/data/v1/action/deleteOne" \
  --header "Content-Type: application/json" \
  --header "api-key: $API_KEY" \
  --data-raw '{
    "dataSource": "Cluster0",
    "database": "sample_mflix",
    "collection": "movies",
    "filter": { "title": "Film Baru" }
  }'
```

### Code snippet 5: Pengganti: API sendiri dengan Express

```js
const express = require("express");
const { MongoClient } = require("mongodb");

const app = express();
const client = new MongoClient(process.env.MONGODB_URI);

app.get("/movie", async (req, res) => {
  const movie = await client.db("sample_mflix").collection("movies")
    .findOne({}, { projection: { title: 1 } });
  res.json(movie);
});

app.listen(3000);
```

## Security and Privacy

API key dan connection string harus disimpan di environment variable, tidak di kode frontend.

## Technical Summary

Setiap operasi adalah request `POST` dengan body JSON.

## Specifications

Status: end-of-life.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Data API | Tidak tersedia sejak 30 September 2025 |
| Express + driver | Alternatif |
| Cloud functions | Alternatif |

## Reference

- [W3Schools: Data API](https://www.w3schools.com/mongodb/mongodb_data_api.php)
- [MongoDB](https://intercom-help.mongodb.com/en/articles/10507162-why-did-i-receive-the-mongodb-app-services-deprecation-email)
