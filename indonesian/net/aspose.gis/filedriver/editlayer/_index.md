---
title: "FileDriver.EditLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileDriver. Membuka lapisan untuk penyuntingan."
type: docs
weight: 70
url: /id/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Membuka lapisan untuk penyuntingan.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Membuka lapisan untuk penyuntingan.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | DriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`VectorLayer`](../../vectorlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| NotSupportedException | Driver tidak dapat menyunting lapisan. |
| IOException | Terjadi kesalahan I/O. |

## Catatan

Driver membuat lapisan internal dengan semua fitur. Namun kami memiliki opsi untuk menggunakan ruang disk alih-alih RAM. Ada driver untuk penggunaan sumber daya yang lebih optimal (lihat dokumentasi driver spesifik). Juga driver dapat menyunting sebuah lapisan jika dapat membuat dan membuka lapisan tersebut.

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


