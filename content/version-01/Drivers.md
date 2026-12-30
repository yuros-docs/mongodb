---
date:2026-12-28T22:05:00+07:00
title: "Drivers"
group: MongoDB
sorts: 66
terms:  database
owner: Agesti Rahmi Gusmita 
description: "Penjelasan Drivers dalam bahasa Indonesia beserta contoh kode"
---

## General

`mongosh` cocok untuk pemakaian interaktif, sedangkan aplikasi memerlukan **driver**, yaitu library penghubung bahasa pemrograman dengan MongoDB. Driver resmi tersedia untuk C, C++, C#, Go, Java, Node.js, PHP, Python, Ruby, Rust, Scala, dan Swift.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | Drivers |
| Kelompok | MongoDB |
| Fitur utama | driver resmi, connection string |
| Sumber | W3Schools |

## Example

### Code snippet 1: Node.js

```js
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);
```

### Code snippet 2: Python

```python
import os
from pymongo import MongoClient

client = MongoClient(os.environ["MONGODB_URI"])
print(client.sample_mflix.movies.find_one())
```

### Code snippet 3: Java

```java
try (MongoClient client = MongoClients.create(System.getenv("MONGODB_URI"))) {
    MongoDatabase db = client.getDatabase("sample_mflix");
    System.out.println(db.getCollection("movies").find().first());
}
```

### Code snippet 4: PHP

```php
<?php
require "vendor/autoload.php";
$client = new MongoDB\Client(getenv("MONGODB_URI"));
$movie = $client->sample_mflix->movies->findOne();
```

### Code snippet 5: C#

```csharp
using MongoDB.Bson;
using MongoDB.Driver;

var client = new MongoClient(Environment.GetEnvironmentVariable("MONGODB_URI"));
var movies = client.GetDatabase("sample_mflix").GetCollection<BsonDocument>("movies");
var first = movies.Find(new BsonDocument()).FirstOrDefault();
```

## Security and Privacy

Jangan menulis username dan password langsung di kode.

## Technical Summary

Driver menerjemahkan perintah bahasa pemrograman ke operasi MongoDB.

## Specifications

Pilih versi driver yang cocok dengan versi server.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| MongoDB Atlas | Didukung lewat connection string |
| Server lokal | Didukung |
| Bahasa lain | Tersedia library komunitas |

## Reference

- W3Schools. (n.d.). *MongoDB drivers*. https://www.w3schools.com/mongodb/mongodb_drivers.php
