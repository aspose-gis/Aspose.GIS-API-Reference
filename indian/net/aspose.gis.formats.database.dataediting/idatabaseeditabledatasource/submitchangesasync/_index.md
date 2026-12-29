---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IDatabaseEditableDataSource मेथड. आपको डेटाबेस में संचित परिवर्तन सहेजने की अनुमति देता है"
type: docs
weight: 10
url: /hi/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

डेटाबेस में संचित परिवर्तन को सहेजने की अनुमति देता है।

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| लेयर | VectorLayer | परिवर्तनों को ट्रैक करने की क्षमता वाला एक लेयर। |
| कनेक्शन | DbConnection | डेटाबेस के लिए एक खुला कनेक्शन। |
| ट्रांज़ैक्शन | DbTransaction | ट्रांज़ैक्शन |

### रिटर्न वैल्यू

टास्क

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException |  |

## टिप्पणियाँ

यदि लेयर के पास परिवर्तनों को ट्रैक करने की क्षमता नहीं है, तो InvalidOperationException अपवाद फेंका जाएगा। यदि कनेक्शन खुला नहीं है, तो InvalidOperationException अपवाद फेंका जाएगा।

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


