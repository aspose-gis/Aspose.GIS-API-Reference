---
title: "इंटरफ़ेस IDatabaseEditableDataSource"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource इंटरफ़ेस। वह ऑब्जेक्ट जो इस इंटरफ़ेस को लागू करता है, लेयर को स्वीकार करने की क्षमता रखता है जिसमें परिवर्तन को ट्रैक करने और उन्हें डेटाबेस में सहेजने की क्षमता होती है।"
type: docs
weight: 1720
url: /hi/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

यह इंटरफ़ेस लागू करने वाला ऑब्जेक्ट लेयर को स्वीकार करने, बदलावों को ट्रैक करने और उन्हें डेटाबेस में सहेजने की क्षमता रखता है।

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | डेटाबेस में संचित परिवर्तन को सहेजने की अनुमति देता है। |

## टिप्पणियाँ

ट्रैक करने योग्य लेयर प्राप्त करने के लिए, डेटा स्रोत को कॉन्फ़िगर करते समय [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) को कॉल करना आवश्यक है और फिर लेयर को [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/) के माध्यम से पुनः प्राप्त करें।

### साथ ही देखें

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


