---
title: "AbstractPath.GetFileName"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode AbstractPath. Mengembalikan nama file dan ekstensi dari AbstractPath ini"
type: docs
weight: 80
url: /id/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Mengembalikan nama file dan ekstensi dari [`AbstractPath`](../) ini.

```csharp
public string GetFileName()
```

### Nilai Kembali

Karakter setelah karakter [`Separator`](../separator/) terakhir dalam [`Location`](../location/). Jika karakter terakhir adalah karakter [`Separator`](../separator/), string kosong dikembalikan. Jika tidak ada karakter [`Separator`](../separator/) dalam [`Location`](../location/), maka [`Location`](../location/) itu sendiri dikembalikan.

## Contoh

Untuk sebuah `AbstractPath` dengan [`Location`](../location/) sama dengan `"/directory/file.txt"` dan [`Separator`](../separator/) sama dengan `'/'`, metode ini mengembalikan `"file.txt"`.

### Lihat Juga

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


