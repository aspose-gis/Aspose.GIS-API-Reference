---
title: "SimpleLabeling Sınıfı"
type: docs
weight: 80
url: /tr/python-net/aspose.gis.rendering.labelings/simplelabeling/
---

**Summary:** A simple labeling places label on every feature.

**Module:** [aspose.gis.rendering.labelings](/psd/python-net/aspose.gis.rendering.labelings/)

**Full Name:** aspose.gis.rendering.labelings.SimpleLabeling

**Inheritance:** Labeling

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [SimpleLabeling()](#SimpleLabeling__1) | [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır. |
| [SimpleLabeling(label_attribute)](#SimpleLabeling_label_attribute_2) | [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır. |
| [SimpleLabeling(other)](#SimpleLabeling_other_3) | [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| font_color | System.Drawing.Color | r/w | Metnin rengini belirler. |
| font_family | dize | r/w | Metni renderlemek için kullanılacak yazı tipi ailesi. Varsayılan, sistem bağımlı bir değerdir. |
| font_size | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | Metnin boyutu. |
| font_style | [FontStyle](/psd/python-net/aspose.gis.rendering.labelings/fontstyle) | r/w | Metne uygulanacak stil. |
| halo_color | System.Drawing.Color | r/w | Metnin etrafındaki halo (çizgi) rengini. |
| halo_size | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | Metnin etrafındaki halo (çizgi) boyutu. |
| label_attribute | string | r/w | Etiketlerin kaynağı olarak kullanılacak öznitelik adı. [None](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) ayarlanmışsa yok sayılır.<br/>            Rendering'den önce ya [SimpleLabeling.label_attribute](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) ya da [None](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) ayarlanmalıdır;<br/>            Aksi takdirde InvalidOperationException fırlatılır. |
| multipart_mode | [MultipartMode](/psd/python-net/aspose.gis.rendering.labelings/multipartmode) | r/w | Çok parçalı geometriler için render davranışını belirtir. Varsayılan, [MultipartMode.ALL](/psd/python-net/aspose.gis.rendering.labelings/multipartmode/) değeridir. |
| null [static] | [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling) | r | Bir [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) örneği alır. |
| placement | [LabelPlacement](/psd/python-net/aspose.gis.rendering.labelings/labelplacement) | r/w | Etiket yerleşimi, etiketlerin özellik geometrilerine göre nasıl konumlandırıldığını belirtir. |
| priority | int | r/w | Bu etiketin, başka bir etiketle çakışması durumunda önceliğini gösterir. Daha düşük öncelikli etiket renderlanmaz.<br/>            Varsayılan 1000'dür. |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [clone()](#clone__1) | Bu örneği klonlar. |


### Constructor: SimpleLabeling() {#SimpleLabeling__1}


```
 SimpleLabeling() 
```

[SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır.

### Constructor: SimpleLabeling(label_attribute) {#SimpleLabeling_label_attribute_2}


```
 SimpleLabeling(label_attribute) 
```

[SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| label_attribute | dize | Etiketlerin kaynağı olarak kullanılacak öznitelik adı. |

### Constructor: SimpleLabeling(other) {#SimpleLabeling_other_3}


```
 SimpleLabeling(other) 
```

[SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) sınıfının yeni bir örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| other | [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling) | Veri kopyalanacak diğer [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/). |

### Method: clone() {#clone__1}


```
 clone() 
```

Bu örneği klonlar.

**Returns**

| Tür | Açıklama |
| :- | :- |
| [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling) | Bu örneğin bir klonu. |


