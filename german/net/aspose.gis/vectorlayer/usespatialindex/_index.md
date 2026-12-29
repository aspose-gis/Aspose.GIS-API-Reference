---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Lädt den räumlichen Index, um das Filtern nach Attributwerten in Filtermethoden wie WhereIntersects und NearestTo zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie forceRebuild, um den Index neu zu erstellen."
type: docs
weight: 210
url: /de/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Lädt den räumlichen Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereIntersects`](../../featuressequence/whereintersects/) und [`NearestTo`](../nearestto/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um den Index neu zu erstellen.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| indexPath | String | Pfad zur Indexdatei. |
| forceRebuild | Boolean | Ob der Index erneut erstellt werden soll, selbst wenn er bereits existiert. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| InvalidOperationException | Der räumliche Index ist bereits für diese Ebene geladen. |
| [GisException](../../gisexception/) | Datei existiert und ist keine von Aspose.GIS erstellte räumliche Indexdatei. |

### Siehe auch

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Lädt den räumlichen Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereIntersects`](../../featuressequence/whereintersects/) und [`NearestTo`](../nearestto/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um den Index neu zu erstellen.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| indexPath | AbstractPath | Pfad zur Indexdatei. |
| forceRebuild | Boolean | Ob der Index erneut erstellt werden soll, selbst wenn er bereits existiert. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| InvalidOperationException | Der räumliche Index ist bereits für diese Ebene geladen. |
| [GisException](../../gisexception/) | Datei existiert und ist keine von Aspose.GIS erstellte räumliche Indexdatei. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


