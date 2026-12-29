---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Пространство имён Aspose.Gis.SpatialReferencing предоставляет классы для работы с пространственными ссылками и системами координат."
type: docs
weight: 750
url: /ru/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` пространство имен предоставляет классы для работы с пространственными ссылками (системами координат).

## Классы

| Класс | Описание |
| --- | --- |
| [Axis](./axis/) | Ось описывает одно измерение SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Класс, содержащий параметры формулы Бурса-Вольфа для преобразования к другому датуму. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Составная SRS объединяет две базовые SRS, ни одна из которых не может быть составной. |
| [Ellipsoid](./ellipsoid/) | Эллипсоид представляет собой эллипсоид, который приближенно описывает землю. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Геоцентрическая SRS — это трехмерная декартова SRS с началом в центре Земли. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Параметры для создания геоцентрической SRS. Параметры имеют разумные значения по умолчанию, поэтому вам потребуется задать только некоторые из них. Если вы присвоите `null` любому параметру, будет использовано значение по умолчанию. |
| [GeographicDatum](./geographicdatum/) | Географический датум связывает долготу и широту с конкретным местом на Земле. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Географическая SRS — это SRS, основанная на долготе и широте. Географическая SRS может быть двумерной или трехмерной. Если географическая SRS трехмерна, то она фактически является составной SRS, состоящей из двумерной SRS и вертикальной SRS. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Параметры для создания географической SRS. Параметры имеют разумные значения по умолчанию, поэтому вам потребуется задать только некоторые из них. Если вы присвоите `null` любому параметру, будет использовано значение по умолчанию. |
| [IdentifiableObject](./identifiableobject/) | Представляет объект, который может иметь код EPSG и имя. |
| [Identifier](./identifier/) | Представляет идентификатор — ссылку на внешнее описание объекта. Если вы создаёте SRS из WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) соответствует ключевому слову "AUTHORITY". |
| [LocalDatum](./localdatum/) | Указывает метод, используемый для измерений в локальной системе пространственных ссылок. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Локальная SRS относится к координатам некоторого объекта, а не к Земле. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian представляет меридиан, на котором долгота определяется как 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Проектированная SRS является результатом применения проекции к географической SRS. Проектированная SRS может быть двумерной или трехмерной. Если проектированная SRS трехмерна, то она фактически является составной SRS, состоящей из двумерной проектированной SRS и одномерной вертикальной SRS. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Параметры для создания проектированной SRS. Некоторые параметры имеют значения по умолчанию. Некоторые параметры имеют разумные значения по умолчанию, поэтому вам не нужно назначать только их. Если вы присвоите `null` этим параметрам, будет использовано значение по умолчанию. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) и [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) не имеют значений по умолчанию — вам необходимо задать какое‑то ненулевое значение для этих свойств. |
| [Projection](./projection/) | Представляет метод проекции с параметрами, который преобразует (долготу, широту) в (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Система пространственных ссылок отображает координаты в места на Земле. Существует несколько типов SRS, см. [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Более того, если тип SRS — Geographic или Projected, SRS может быть составной или одиночной, см. [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | Преобразование системы пространственных ссылок преобразует геометрии из исходной системы пространственных ссылок в целевую систему пространственных ссылок. |
| [TransformationException](./transformationexception/) | Исключение трансформации выбрасывается, когда происходит ошибка во время преобразования координаты или создания трансформации. |
| [Unit](./unit/) | Представляет единицу измерения. |
| [VerticalDatum](./verticaldatum/) | Указывает метод, используемый для вертикальных измерений. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Вертикальная СРС — это одноразмерная СРС, описывающая высотные координаты. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [AxisDirection](./axisdirection/) | Направление оси определяет направление, в котором указывает ось. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Представляет порядок осей в геоцентрической СРС. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Представляет порядок осей в географической СРС. |
| [ParameterType](./parametertype/) | Определяет тип параметра в [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Представляет порядок осей в географической СРС. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Представляет тип пространственной системы координат. |


