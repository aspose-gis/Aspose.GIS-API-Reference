---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος AbstractPath. Επιστρέφει το όνομα αρχείου και την επέκταση αυτού του AbstractPath"
type: docs
weight: 80
url: /el/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Επιστρέφει το όνομα αρχείου και την επέκταση αυτού του [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Τιμή επιστροφής

Οι χαρακτήρες μετά τον τελευταίο χαρακτήρα [`Separator`](../separator/) στη [`Location`](../location/). Εάν ο τελευταίος χαρακτήρας είναι ο χαρακτήρας [`Separator`](../separator/), επιστρέφεται μια κενή συμβολοσειρά. Εάν δεν υπάρχουν χαρακτήρες [`Separator`](../separator/) στη [`Location`](../location/), επιστρέφεται η ίδια η [`Location`](../location/).

## Παραδείγματα

Για ένα `AbstractPath` με [`Location`](../location/) ίσο με `\"/directory/file.txt\"` και [`Separator`](../separator/) ίσο με `'/'`, αυτή η μέθοδος επιστρέφει `\"file.txt\"`.

### Δείτε επίσης

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


