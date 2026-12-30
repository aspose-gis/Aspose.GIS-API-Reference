---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IDatabaseDataSource yöntemi. Coğrafi veri okuma yöntemi"
type: docs
weight: 10
url: /tr/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Coğrafi verileri okuma yöntemi.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bağlantı | DbConnection | Connection nesnesi. |
| sqlParametrs | IDictionary`2 | SQL parametreleri kümesi |

### Dönüş Değeri

Talep üzerine ek geometri dönüşümleri gerçekleştirmek için ReadVectorWrapper içinde sarılmış InMemoryLayer'ın tek bir örneğini döndürür.

## Açıklamalar

Bağlantının yapılandırılmış ve açık durumda olması gerekir.

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

İşlem içinde coğrafi verileri okuma yöntemi..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| bağlantı | DbConnection | Connection nesnesi. |
| işlem | DbTransaction | Geçerli işlem. |
| sqlParametrs | IDictionary`2 | SQL parametreleri kümesi |

### Dönüş Değeri

Talep üzerine ek geometri dönüşümleri gerçekleştirmek için ReadVectorWrapper içinde sarılmış InMemoryLayer'ın tek bir örneğini döndürür.

## Açıklamalar

Bağlantının yapılandırılmış ve açık durumda olması gerekir.

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


