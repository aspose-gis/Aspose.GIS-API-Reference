---
title: "AbstractPath.Combine"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode AbstractPath. Menggabungkan AbstractPath ini dengan komponen jalur yang ditentukan"
type: docs
weight: 50
url: /id/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Menggabungkan [`AbstractPath`](../) ini dengan komponen jalur yang ditentukan.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| location | String | Komponen jalur untuk ditambahkan ke [`AbstractPath`](../) ini. |

### Nilai Kembali

Sebuah [`AbstractPath`](../) baru yang menunjuk ke sebuah [`Location`](../location/) yang merupakan kombinasi lokasi dari [`AbstractPath`](../) ini dan argumen.

## Catatan

Biasanya metode ini tidak boleh dioverride oleh subclass. Implementasi default menggabungkan [`Location`](../location/) ini dengan argumen dan memanggil metode [`WithLocation`](../withlocation/) dengan string yang digabungkan sebagai argumen. Hasil kombinasi didefinisikan sebagai berikut: Jika argumen dimulai dengan [`Separator`](../separator/), hasil kombinasi sama dengan argumen; Jika tidak, jika [`Location`](../location/) diakhiri dengan [`Separator`](../separator/), hasil kombinasi sama dengan ` + `; Jika tidak, hasilnya sama dengan ` + + `

### Lihat Juga

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


