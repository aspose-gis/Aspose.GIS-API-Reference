---
title: "Kelas AbstractPath"
type: docs
weight: 10
url: /id/python-net/aspose.gis/abstractpath/
---

**Summary:** An <c>AbstractPath</c> is a base class for classes that specify a unique location in an environment similar to a filesystem,<br/>            like a local filesystem, a remote file storage or a ZIP archive, among others.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.AbstractPath

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Deskripsi** |
| :- | :- | :- | :- |
| lokasi | string | r | Mendapatkan representasi string dari lokasi <c>AbstractPath</c> ini. |
| separator | char | r | Mendapatkan karakter pemisah yang digunakan untuk memisahkan tingkat direktori dari string [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/). |
## **Methods**
| **Name** | **Deskripsi** |
| :- | :- |
| [combine(location)](#combine_location_1) | Menggabungkan [AbstractPath] ini dengan komponen jalur yang ditentukan. |
| delete() | Menghapus file yang ditunjuk oleh jalur ini. |
| [from_local_path(path)](#from_local_path_path_2) | Membuat sebuah [AbstractPath] yang mewakili lokasi pada sistem berkas lokal. |
| [from_stream(stream)](#from_stream_stream_3) | Membuat sebuah [AbstractPath] dari aliran. |
| [get_extension()](#get_extension__4) | Mengembalikan ekstensi dari [AbstractPath] ini. |
| [get_file_name()](#get_file_name__5) | Mengembalikan nama berkas dan ekstensi dari [AbstractPath] ini. |
| [get_file_name_without_extension()](#get_file_name_without_extension__6) | Mengembalikan nama berkas dari [AbstractPath] ini tanpa ekstensi. |
| [is_file()](#is_file__7) | Mendapatkan nilai yang menunjukkan apakah jalur ini menunjuk ke berkas yang ada dan dapat dibuka untuk membaca. |
| [list_directory()](#list_directory__8) | Mengembalikan jalur yang berada di dalam <c>AbstractPath</c>, jika itu adalah direktori. |
| [open(access)](#open_access_9) | Membuka <c>AbstractPath</c> ini sebagai file. |
| [with_extension(new_extension)](#with_extension_new_extension_10) | Mengembalikan sebuah [AbstractPath] baru dengan ekstensi berkas yang diubah ke nilai yang ditentukan. |


### Method: combine(location) {#combine_location_1}


```
 combine(location) 
```

Menggabungkan [AbstractPath] ini dengan komponen jalur yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| location | string | Komponen jalur untuk ditambahkan ke [AbstractPath] ini. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Sebuah [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) baru yang menunjuk ke [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) yang merupakan kombinasi lokasi-lokasi dari [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) ini dan<br/>            argumen. |


### Method: from_local_path(path)  [static] {#from_local_path_path_2}


```
 from_local_path(path) 
```

Membuat sebuah [AbstractPath] yang mewakili lokasi pada sistem berkas lokal.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| path | string | Sebuah jalur pada sistem berkas lokal, seperti <c>"C:\\file.shp"</c> atau <c>"D:\\directory\\"</c>. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Sebuah [AbstractPath] yang mewakili lokasi yang didefinisikan oleh <paramref name="path" />. |


### Method: from_stream(stream)  [static] {#from_stream_stream_3}


```
 from_stream(stream) 
```

Membuat sebuah [AbstractPath] dari aliran.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| stream | _io.BufferedRandom | Aliran untuk membuat sebuah [AbstractPath] dari. <c>Aspose.GIS</c> tidak membuang aliran tersebut. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Sebuah instance dari [AbstractPath] dengan aliran yang ditentukan sebagai isinya. |


### Method: get_extension() {#get_extension__4}


```
 get_extension() 
```

Mengembalikan ekstensi dari [AbstractPath] ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Ekstensi dari [AbstractPath] ini (termasuk titik ".") atau<br/>            string kosong jika [AbstractPath] tidak memiliki ekstensi. |


### Method: get_file_name() {#get_file_name__5}


```
 get_file_name() 
```

Mengembalikan nama berkas dan ekstensi dari [AbstractPath] ini.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | Karakter setelah karakter [AbstractPath.separator] terakhir dalam [AbstractPath.location]. Jika<br/>            karakter terakhir adalah karakter [AbstractPath.separator], string kosong dikembalikan. Jika tidak ada<br/>            karakter [AbstractPath.separator] dalam [AbstractPath.location], maka [AbstractPath.location] itu sendiri<br/>            dikembalikan. |


### Method: get_file_name_without_extension() {#get_file_name_without_extension__6}


```
 get_file_name_without_extension() 
```

Mengembalikan nama berkas dari [AbstractPath] ini tanpa ekstensi.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| string | String yang dikembalikan oleh [AbstractPath.get_file_name()] dikurangi titik terakhir dan semua karakter setelahnya. |


### Method: is_file() {#is_file__7}


```
 is_file() 
```

Mendapatkan nilai yang menunjukkan apakah jalur ini menunjuk ke berkas yang ada dan dapat dibuka untuk membaca.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| bool | <see langword="true" /> jika lokasi mengarah ke file; <see langword="false" /> sebaliknya. |


### Method: list_directory() {#list_directory__8}


```
 list_directory() 
```

Mengembalikan jalur yang berada di dalam <c>AbstractPath</c>, jika itu adalah direktori.

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| System.Collections.Generic.IEnumerable<AbstractPath> | Jalur yang terletak di dalam <c>AbstractPath</c> ini. |


### Method: open(access) {#open_access_9}


```
 open(access) 
```

Membuka <c>AbstractPath</c> ini sebagai file.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| akses | System.IO.FileAccess | Menentukan subset operasi yang dapat dilakukan pada aliran. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| _io.BufferedRandom | Aliran yang dibuka dengan FileAccess yang ditentukan. |


### Method: with_extension(new_extension) {#with_extension_new_extension_10}


```
 with_extension(new_extension) 
```

Mengembalikan sebuah [AbstractPath] baru dengan ekstensi berkas yang diubah ke nilai yang ditentukan.

**Parameters:**

| Parameter | Tipe | Deskripsi |
| :- | :- | :- |
| new_extension | string | Ekstensi baru. |

**Returns**

| Tipe | Deskripsi |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Sebuah [AbstractPath] baru yang mengarah ke file di direktori yang sama, tetapi dengan ekstensi baru. |


