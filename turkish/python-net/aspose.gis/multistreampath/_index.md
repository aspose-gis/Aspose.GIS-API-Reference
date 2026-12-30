---
title: "MultiStreamPath Sınıfı"
type: docs
weight: 2760
url: /tr/python-net/aspose.gis/multistreampath/
---

**Summary:** This class works with formats which contains several files.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.MultiStreamPath

**Inheritance:** AbstractPath

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [MultiStreamPath(entry_file_name, file_names, streams)](#MultiStreamPath_entry_file_name_file_names_streams_1) | [MultiStreamPath](/psd/python-net/aspose.gis/multistreampath/) sınıfının yeni bir örneğini başlatır. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| location | dize | r | Bu <c>AbstractPath</c> konumunun dize temsilini alır. |
| separator | char | r | [MultiStreamPath.location](/psd/python-net/aspose.gis/multistreampath/) dizesinin dizin seviyelerini ayırmak için kullanılan ayırıcı karakteri alır. |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [combine(location)](#combine_location_1) | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesini belirtilen yol bileşenleriyle birleştirir. |
| delete() | Bu yolun işaret ettiği bir dosyayı siler. |
| [from_local_path(path)](#from_local_path_path_2) | Yerel dosya sisteminde bir konumu temsil eden bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) oluşturur. |
| [from_stream(stream)](#from_stream_stream_3) | Bir akıştan bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) oluşturur. |
| [get_extension()](#get_extension__4) | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin uzantısını döndürür. |
| [get_file_name()](#get_file_name__5) | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin dosya adını ve uzantısını döndürür. |
| [get_file_name_without_extension()](#get_file_name_without_extension__6) | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin uzantısız dosya adını döndürür. |
| [is_file()](#is_file__7) | Bu yolun okuma için açılabilecek mevcut bir dosyayı işaret edip etmediğini gösteren bir değer alır. |
| [list_directory()](#list_directory__8) | Bu bir dizinse, bu <c>AbstractPath</c> içinde bulunan yolları döndürür. |
| [open(access)](#open_access_9) | Veri erişimi için bir yol olarak açık akışlı çoklu dosya formatlarının bir kümesini soyutlar. |
| [with_extension(new_extension)](#with_extension_new_extension_10) | Dosya uzantısı belirtilen değere değiştirilen yeni bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) döndürür. |


### Constructor: MultiStreamPath(entry_file_name, file_names, streams) {#MultiStreamPath_entry_file_name_file_names_streams_1}


```
 MultiStreamPath(entry_file_name, file_names, streams) 
```

[MultiStreamPath](/psd/python-net/aspose.gis/multistreampath/) sınıfının yeni bir örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| entry_file_name | dize | Giriş dosyasının adı. |
| file_names | dize | Dosya adları. |
| streams | _io.BufferedRandom[] | Akışlar. |

### Method: combine(location) {#combine_location_1}


```
 combine(location) 
```

Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesini belirtilen yol bileşenleriyle birleştirir.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| location | string | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesine eklenecek bir yol bileşeni. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin konumlarının bir kombinasyonu olan bir [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) öğesine işaret eden yeni bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) ve<br/>            argüman. |


### Method: from_local_path(path)  [static] {#from_local_path_path_2}


```
 from_local_path(path) 
```

Yerel dosya sisteminde bir konumu temsil eden bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) oluşturur.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| yol | dize | Yerel dosya sistemindeki bir yol, örneğin <c>"C:\\file.shp"</c> veya <c>"D:\\directory\\"</c>. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | <paramref name="path" /> tarafından tanımlanan konumu temsil eden bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/). |


### Method: from_stream(stream)  [static] {#from_stream_stream_3}


```
 from_stream(stream) 
```

Bir akıştan bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) oluşturur.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| stream | _io.BufferedRandom | Bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) oluşturmak için bir akış. <c>Aspose.GIS</c> akışı serbest bırakmaz. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Belirtilen akışı içeriği olarak içeren bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) örneği. |


### Method: get_extension() {#get_extension__4}


```
 get_extension() 
```

Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin uzantısını döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| string | Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin uzantısı (nokta "." dahil) veya<br/>            uzantısı olmayan [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) için boş bir dize. |


### Method: get_file_name() {#get_file_name__5}


```
 get_file_name() 
```

Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin dosya adını ve uzantısını döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| string | Bu [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) içindeki son [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) karakterinden sonraki karakterler. Eğer<br/>            son karakter [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) ise, boş bir dize döndürülür. Eğer [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) içinde [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) karakteri yoksa, [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) kendisi<br/>            döndürülür. |


### Method: get_file_name_without_extension() {#get_file_name_without_extension__6}


```
 get_file_name_without_extension() 
```

Bu [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) öğesinin uzantısız dosya adını döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| string | [AbstractPath.get_file_name()](/psd/python-net/aspose.gis/abstractpath/) tarafından döndürülen dize, son nokta ve ondan sonraki tüm karakterler çıkarıldıktan sonra. |


### Method: is_file() {#is_file__7}


```
 is_file() 
```

Bu yolun okuma için açılabilecek mevcut bir dosyayı işaret edip etmediğini gösteren bir değer alır.

**Returns**

| Tür | Açıklama |
| :- | :- |
| bool | <see langword=\"true\" /> eğer konum bir dosyaya işaret ediyorsa; <see langword=\"false\" /> aksi takdirde. |


### Method: list_directory() {#list_directory__8}


```
 list_directory() 
```

Bu bir dizinse, bu <c>AbstractPath</c> içinde bulunan yolları döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| System.Collections.Generic.IEnumerable<AbstractPath> | Bu <c>AbstractPath</c> içinde bulunan yollar. |


### Method: open(access) {#open_access_9}


```
 open(access) 
```

Veri erişimi için bir yol olarak açık akışlı çoklu dosya formatlarının bir kümesini soyutlar.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| erişim | System.IO.FileAccess | Bir akış üzerinde gerçekleştirilebilecek işlem alt kümesini belirtir. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| _io.BufferedRandom | Bu, bir   veya istemci tarafından başlangıçta geçirilen akış olabilir. |


### Method: with_extension(new_extension) {#with_extension_new_extension_10}


```
 with_extension(new_extension) 
```

Dosya uzantısı belirtilen değere değiştirilen yeni bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) döndürür.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| yeni_uzantı | dize | Yeni bir uzantı. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Aynı dizinde bir dosyaya işaret eden, ancak yeni bir uzantıya sahip yeni bir [AbstractPath](/psd/python-net/aspose.gis/abstractpath/). |


