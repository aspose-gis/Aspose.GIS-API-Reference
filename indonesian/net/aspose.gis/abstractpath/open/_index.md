---
title: "AbstractPath.Open"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode AbstractPath. Membuka AbstractPath ini sebagai file"
type: docs
weight: 120
url: /id/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Membuka `AbstractPath` ini sebagai berkas.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| akses | FileAccess | Menentukan subset operasi yang dapat dilakukan pada Stream. |

### Nilai Kembali

Sebuah Stream yang dibuka dengan FileAccess yang ditentukan.

## Catatan

Jika *access* memiliki flag Write yang diatur, dan file tidak ada, pewaris harus membuatnya. Sebuah `AbstractPath` dapat dibuka berkali‑kali oleh `Aspose.GIS`. Hal ini diperlukan untuk membaca file secara independen dengan beberapa stream. Anda tidak boleh menyimpan hasil dalam cache, melainkan mengembalikan Stream baru setiap kali metode ini dipanggil.

### Lihat Juga

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


