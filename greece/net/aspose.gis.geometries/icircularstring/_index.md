---
title: "Διεπαφή ICircularString"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Διεπαφή Aspose.Gis.Geometries.ICircularString. Μια καμπύλη πολλαπλών κορυφών με κυκλική παρεμβολή μεταξύ των σημείων."
type: docs
weight: 2740
url: /el/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Μία καμπύλη πολλαπλών κορυφών με κυκλική παρεμβολή μεταξύ των σημείων.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Λαμβάνει ένα επεξεργάσιμο αντίγραφο αυτής της γεωμετρίας. |

## Σχόλια

Το `CircularString` αποτελείται από ένα ή περισσότερα τμήματα κυκλικών τόξων συνδεδεμένα άκρη με άκρη. Τα πρώτα τρία σημεία ορίζουν το πρώτο τμήμα. Το πρώτο σημείο είναι το σημείο εκκίνησης του τόξου. Το δεύτερο σημείο είναι οποιοδήποτε ενδιάμεσο σημείο στο τόξο εκτός από το σημείο εκκίνησης ή λήξης. Το τρίτο σημείο είναι το σημείο λήξης του τόξου. Τα επόμενα τόξα ορίζονται μόνο από τα ενδιάμεσα και τα τελικά σημεία τους, καθώς το σημείο εκκίνησης ορίζεται έμμεσα ως το σημείο λήξης του προηγούμενου τμήματος.

### Δείτε επίσης

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


