---
title: "Kelas License"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.License. Menyediakan metode untuk melisensikan komponen"
type: docs
weight: 3410
url: /id/net/aspose.gis/license/
---
## License class

Menyediakan metode untuk melisensikan komponen.

```csharp
public class License
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [License](license/)() | Menginisialisasi instance baru dari kelas ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | Melisensikan komponen. |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | Melisensikan komponen. |

## Contoh

Dalam contoh ini, akan dilakukan upaya untuk menemukan file lisensi bernama MyLicense.lic di folder yang berisi komponen, di folder yang berisi assembly pemanggil, di folder assembly entri, dan kemudian di sumber daya tersemat dari assembly pemanggil.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

file jar komponen:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


