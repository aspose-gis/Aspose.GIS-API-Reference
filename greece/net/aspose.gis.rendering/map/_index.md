---
title: "Κλάση Map"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Κλάση Aspose.Gis.Rendering.Map. Το Map είναι μια συλλογή επιπέδων που μπορούν να αποδοθούν το ένα πάνω στο άλλο μέσω του Renderer"
type: docs
weight: 4170
url: /el/net/aspose.gis.rendering/map/
---
## Map class

Το Map είναι μια συλλογή επιπέδων που μπορούν να αποδοθούν το ένα πάνω στο άλλο μέσω του [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Map](map/#constructor)() | Δημιουργεί νέα παρουσία της κλάσης `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Δημιουργεί νέα παρουσία της κλάσης `Map`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Χρώμα φόντου του χάρτη. Προεπιλογή είναι Διαφανές. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Επιστρέφει τον αριθμό των επιπέδων στον χάρτη. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Καθορίζει τα όρια του χάρτη για απόδοση. Εάν οριστεί σε `null`, η έκταση υπολογίζεται κατά την απόδοση ώστε να περιλαμβάνει όλες τις γεωμετρίες σε όλα τα επίπεδα. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Οπτικό ύψος του χάρτη. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Επιστρέφει το επίπεδο στο καθορισμένο δείκτη. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Καθορίζει την επένδυση (padding) που θα προστεθεί στην έκταση. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Ανάλυση που θα χρησιμοποιηθεί για την απόδοση αυτού του χάρτη και για τη μετατροπή μεταξύ των [`Measurement`](../measurement/). Προεπιλογή είναι 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | `[`SpatialReferenceSystem`](./spatialreferencesystem/) του χάρτη.` |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Οπτικό πλάτος του χάρτη. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Προσθέτει ένα επίπεδο στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Δημιουργεί ένα [`VectorMapLayer`](../vectormaplayer/) με προεπιλεγμένο symbolizer και το προσθέτει στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Δημιουργεί ένα [`RasterMapLayer`](../rastermaplayer/) με προεπιλεγμένο colorizer και το προσθέτει στον χάρτη. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../vectormaplayer/) στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Αποδεσμεύει πόρους. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Επιστρέφει έναν enumerator που διατρέχει τα επίπεδα στον χάρτη. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Αποδίδει τον χάρτη σε ένα αρχείο. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Αποδίδει τον χάρτη σε ένα αρχείο. |

### Δείτε επίσης

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


