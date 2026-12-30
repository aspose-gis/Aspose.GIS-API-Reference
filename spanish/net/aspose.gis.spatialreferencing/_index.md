---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "El espacio de nombres Aspose.Gis.SpatialReferencing proporciona clases para trabajar con referencias espaciales y sistemas de referencia de coordenadas."
type: docs
weight: 750
url: /es/net/aspose.gis.spatialreferencing/
---
El espacio de nombres `Aspose.Gis.SpatialReferencing` proporciona clases para trabajar con referencias espaciales (sistemas de referencia de coordenadas).

## Clases

| Clase | Descripción |
| --- | --- |
| [Axis](./axis/) | Un eje describe una dimensión del SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Clase que contiene los parámetros de la fórmula Bursa-Wolf para transformar a otro datum. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Un SRS compuesto une dos SRS subyacentes, ninguno de los cuales puede ser compuesto. |
| [Ellipsoid](./ellipsoid/) | El elipsoide representa un elipsoide, que aproxima la Tierra. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | El SRS geocéntrico es un SRS cartesiano tridimensional con origen en el centro de la Tierra. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parámetros para crear un SRS geocéntrico. Los parámetros tienen valores predeterminados razonables, por lo que solo tendrás que asignar algunos de ellos. Si asignas `null` a cualquier parámetro, se utilizará un valor predeterminado. |
| [GeographicDatum](./geographicdatum/) | El datum geográfico relaciona la longitud y latitud con un lugar particular en la Tierra. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Un SRS geográfico es un SRS que se basa en la longitud y latitud. Un SRS geográfico puede ser bidimensional o tridimensional. Si el SRS geográfico es tridimensional, entonces en realidad es un SRS compuesto de un SRS bidimensional y un SRS vertical. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parámetros para crear un SRS geográfico. Los parámetros tienen valores predeterminados razonables, por lo que solo tendrás que asignar algunos de ellos. Si asignas `null` a cualquier parámetro, se utilizará un valor predeterminado. |
| [IdentifiableObject](./identifiableobject/) | Representa un objeto que puede tener un código EPSG y un nombre. |
| [Identifier](./identifier/) | Representa un identificador: una referencia a la descripción externa de un objeto. Si creas un SRS a partir de WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) corresponde a la palabra clave "AUTHORITY". |
| [LocalDatum](./localdatum/) | Indica el método utilizado para mediciones en el sistema de referencia espacial local. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | El SRS local relaciona coordenadas con algún objeto, no con la Tierra. |
| [PrimeMeridian](./primemeridian/) | El Meridiano Principal representa un meridiano en el que la longitud se define como 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | El SRS proyectado es el resultado de aplicar una proyección a un SRS geográfico. Un SRS proyectado puede ser bidimensional o tridimensional. Si el SRS proyectado es tridimensional, entonces en realidad es un SRS compuesto de un SRS proyectado bidimensional y un SRS vertical unidimensional. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parámetros para crear un SRS proyectado. Algunos de los parámetros tienen valores predeterminados. Algunos parámetros tienen valores predeterminados razonables, por lo que no tienes que asignar solo esos. Si asignas `null` a esos parámetros, se utilizará un valor predeterminado. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) y [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) no tienen valores predeterminados; debes asignar algún valor no `null` a estas propiedades. |
| [Projection](./projection/) | Representa un método de proyección con parámetros, que transforma (longitud, latitud) a (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | El sistema de referencia espacial asigna coordenadas a lugares en la Tierra. Hay diferentes tipos de SRS, vea [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Además, si el tipo de SRS es Geográfico o Proyectado, el SRS puede ser compuesto o simple, vea [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | La transformación del sistema de referencia espacial transforma geometrías del sistema de referencia espacial de origen al sistema de referencia espacial de destino. |
| [TransformationException](./transformationexception/) | Se lanza una excepción de transformación cuando ocurre un error durante la transformación de coordenadas o durante la creación de la transformación. |
| [Unit](./unit/) | Representa la unidad de medida. |
| [VerticalDatum](./verticaldatum/) | Indica el método utilizado para mediciones verticales. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | El SRS vertical es un SRS unidimensional que describe coordenadas de altura. |
## Enumeración

| Enumeración | Descripción |
| --- | --- |
| [AxisDirection](./axisdirection/) | La dirección del eje define la dirección en la que apunta el eje. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Representa el orden de los ejes en el SRS geocéntrico. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Representa el orden de los ejes en el SRS geográfico. |
| [ParameterType](./parametertype/) | Determina el tipo de parámetro en [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Representa el orden de los ejes en el SRS geográfico. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Representa el tipo de sistema de referencia espacial. |


