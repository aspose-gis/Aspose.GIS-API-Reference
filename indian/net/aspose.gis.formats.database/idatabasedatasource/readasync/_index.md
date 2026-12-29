---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IDatabaseDataSource मेथड। भू-स्थानिक डेटा पढ़ने के लिए मेथड"
type: docs
weight: 10
url: /hi/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

जियोस्पेशियल डेटा पढ़ने के लिए मेथड।

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कनेक्शन | DbConnection | कनेक्शन ऑब्जेक्ट। |
| sqlParametrs | IDictionary`2 | SQL पैरामीटरों का सेट |

### रिटर्न वैल्यू

एकल InMemoryLayer का उदाहरण लौटाता है जो ReadVectorWrapper में लिपटा हुआ है, ताकि आवश्यकता पर अतिरिक्त ज्यामिति रूपांतरण किए जा सकें।

## टिप्पणियाँ

कनेक्शन को कॉन्फ़िगर किया जाना चाहिए और खुली स्थिति में होना चाहिए।

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

ट्रांज़ैक्शन के भीतर जियोस्पेशियल डेटा पढ़ने के लिए मेथड..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कनेक्शन | DbConnection | कनेक्शन ऑब्जेक्ट। |
| ट्रांज़ैक्शन | DbTransaction | वर्तमान लेनदेन. |
| sqlParametrs | IDictionary`2 | SQL पैरामीटरों का सेट |

### रिटर्न वैल्यू

एकल InMemoryLayer का उदाहरण लौटाता है जो ReadVectorWrapper में लिपटा हुआ है, ताकि आवश्यकता पर अतिरिक्त ज्यामिति रूपांतरण किए जा सकें।

## टिप्पणियाँ

कनेक्शन को कॉन्फ़िगर किया जाना चाहिए और खुली स्थिति में होना चाहिए।

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


