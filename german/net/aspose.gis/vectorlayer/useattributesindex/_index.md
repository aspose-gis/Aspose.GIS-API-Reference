---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Lädt den Attribut-Index, um das Filtern nach Attributwerten in Filtermethoden wie WhereGreater zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie forceRebuild, um die Index-Neuerstellung zu erzwingen."
type: docs
weight: 200
url: /de/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Lädt den Attribut-Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereGreater`](../../featuressequence/wheregreater/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Index-Neuerstellung zu erzwingen.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| indexPath | String | Pfad zur Indexdatei. |
| attributeName | String | Name des Attributs, für das der Index erstellt werden soll. |
| forceRebuild | Boolean | Ob der Index erneut erstellt werden soll, selbst wenn er bereits existiert. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Ein Attribut mit diesem Namen existiert nicht im Layer. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| InvalidOperationException | Der Index für das angegebene Attribut ist bereits für diesen Layer geladen. |
| [GisException](../../gisexception/) | Die Datei existiert und ist keine von Aspose.GIS erstellte Attribut-Indexdatei. |

### Siehe auch

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Lädt den Attribut-Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereGreater`](../../featuressequence/wheregreater/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Index-Neuerstellung zu erzwingen.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| indexPath | AbstractPath | Pfad zur Indexdatei. |
| attributeName | String | Name des Attributs, für das der Index erstellt werden soll. |
| forceRebuild | Boolean | Ob der Index erneut erstellt werden soll, selbst wenn er bereits existiert. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | Ein Attribut mit diesem Namen existiert nicht im Layer. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| InvalidOperationException | Der Index für das angegebene Attribut ist bereits für diesen Layer geladen. |
| [GisException](../../gisexception/) | Die Datei existiert und ist keine von Aspose.GIS erstellte Attribut-Indexdatei. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


