---
title: "Dataset.Open"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Dataset. تفتح مجموعة البيانات"
type: docs
weight: 20
url: /ar/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

يفتح مجموعة البيانات.

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| المسار | String | المسار إلى مجموعة البيانات. |
| محرك | FileDriver | المحرك للاستخدام. |

### قيمة الإرجاع

مثال من [`Dataset`](../).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المسار هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة مجموعة البيانات. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

يفتح مجموعة البيانات.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| المسار | AbstractPath | المسار إلى مجموعة البيانات. |
| محرك | FileDriver | المحرك للاستخدام. |

### قيمة الإرجاع

مثال من [`Dataset`](../).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المسار هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة مجموعة البيانات. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

يفتح مجموعة البيانات.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| المسار | String | المسار إلى مجموعة البيانات. |
| محرك | FileDriver | المحرك للاستخدام. |
| الخيارات | DriverOptions | خيارات خاصة بالمشغل. |

### قيمة الإرجاع

مثال من [`Dataset`](../).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentException | كائن Options له نوع غير صحيح لهذا المشغل. |
| ArgumentNullException | المسار هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة مجموعة البيانات. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

يفتح مجموعة البيانات.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| المسار | AbstractPath | المسار إلى مجموعة البيانات. |
| محرك | FileDriver | المحرك للاستخدام. |
| الخيارات | DriverOptions | خيارات خاصة بالمشغل. |

### قيمة الإرجاع

مثال من [`Dataset`](../).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentException | كائن Options له نوع غير صحيح لهذا المشغل. |
| ArgumentNullException | المسار هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة مجموعة البيانات. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

يفتح مجموعة البيانات.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاتصال | IDbConnection | تم فتح الاتصال بقاعدة البيانات. |
| محرك | DatabaseDriver | المحرك للاستخدام. |

### قيمة الإرجاع

مثال من [`Dataset`](../).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentException | كائن Options له نوع غير صحيح لهذا المشغل. |
| ArgumentNullException | المسار هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة مجموعة البيانات. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


