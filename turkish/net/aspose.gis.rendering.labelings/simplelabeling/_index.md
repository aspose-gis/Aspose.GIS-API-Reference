---
title: "Class SimpleLabeling"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling sınıfı. Basit bir etiketleme, her özelliğe etiket yerleştirir."
type: docs
weight: 4150
url: /tr/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Basit bir etiketleme, her özelliğe etiket yerleştirir.

```csharp
public class SimpleLabeling : Labeling
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | `SimpleLabeling` sınıfının yeni bir örneğini başlatır. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | `SimpleLabeling` sınıfının yeni bir örneğini başlatır. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | `SimpleLabeling` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Bir özelliği işlemeden önce bu etiketlemeyi yapılandırmak için kullanılan bir geri çağırma. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Metnin rengini belirler. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Metni renderlemek için kullanılacak yazı tipi ailesi. Varsayılan, sistem bağımlı bir değerdir. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Metnin boyutu. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Metne uygulanacak stil. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Özellik geometrisini etiketleme için değiştirilmiş bir geometriyle değiştirme yolu sağlar. Bu geri çağırma, [`FeatureBasedConfiguration`](./featurebasedconfiguration/) sonrası ilk kez çalıştırılır. Varsayılan `null`dır (özellik geometrisi olduğu gibi kullanılır). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Metnin etrafındaki halo (çizgi) rengi. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Metnin etrafındaki halo (çizgi) boyutu. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Etiketlerin kaynağı olarak kullanılacak öznitelik adı. [`LabelExpression`](./labelexpression/) ayarlanmışsa yok sayılır. Renderlemeden önce [`LabelAttribute`](./labelattribute/) veya [`LabelExpression`](./labelexpression/) ayarlanmış olmalıdır; aksi takdirde InvalidOperationException fırlatılır. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Etiket metnini özelleştirme ve biçimlendirme yolu sağlar. Ayarlanırsa, [`LabelAttribute`](./labelattribute/) değerini geçersiz kılar. Renderlemeden önce [`LabelAttribute`](./labelattribute/) veya [`LabelExpression`](./labelexpression/) ayarlanmış olmalıdır; aksi takdirde InvalidOperationException fırlatılır. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Çok parçalı geometriler için renderleme davranışını belirtir. Varsayılan All'dir. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Etiket yerleşimi, etiketlerin özelliğin geometrilerine göre nasıl konumlandırıldığını belirtir. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Bu etiketin başka bir etiketle çakışması durumunda önceliğini gösterir. Daha düşük öncelikli etiket renderlenmez. Varsayılan 1000'dir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Bu örneği klonlar. |

### Ayrıca Bakınız

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


