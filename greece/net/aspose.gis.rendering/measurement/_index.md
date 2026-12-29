---
title: "Δομή Measurement"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Δομή Aspose.Gis.Rendering.Measurement. Ένας αριθμός που υποδεικνύει μια μέτρηση απόδοσης"
type: docs
weight: 4190
url: /el/net/aspose.gis.rendering/measurement/
---
## Measurement structure

Ένας αριθμός που υποδεικνύει μια μέτρηση απόδοσης.

```csharp
public struct Measurement
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | Δημιουργεί νέα παρουσία. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | Μέτρηση μηδενικού μήκους. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | Μονάδα μέτρησης. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | Ένας αριθμός που υποδεικνύει το μήκος της μέτρησης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε ίντσες. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε μονάδες Χωρικής Αναφοράς χαρτών. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε μέτρα στη Γη. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε χιλιοστά. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε εικονοστοιχεία. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε σημεία. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | Επιστρέφει αυτό το αντικείμενο μετατρεπόμενο σε συμβολοσειρά. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | Διαιρέστε τη μέτρηση με τον παράγοντα. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | Επιστρέφει ένα νέο αντικείμενο του `Measurement` που αντιπροσωπεύει το μήκος σε εικονοστοιχεία. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | Πολλαπλασιάζει τη μέτρηση με τον παράγοντα. |

### Δείτε επίσης

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


