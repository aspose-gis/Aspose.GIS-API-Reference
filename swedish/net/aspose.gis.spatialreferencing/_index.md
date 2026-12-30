---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing-namnområdet tillhandahåller klasser för att arbeta med rumsliga referenser och koordinatreferenssystem."
type: docs
weight: 750
url: /sv/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` namnutrymme tillhandahåller klasser för att arbeta med rumsliga referenser (koordinatreferenssystem).

## Klasser

| Klass | Beskrivning |
| --- | --- |
| [Axis](./axis/) | En axel beskriver en dimension av SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Klass som innehåller parametrar för Bursa‑Wolf‑formeln för att transformera till ett annat datum. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Sammansatt SRS förenar två underliggande SRS, där ingen av dem kan vara sammansatt. |
| [Ellipsoid](./ellipsoid/) | Ellipsoid representerar en ellipsoid som approximera jorden. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Geocentrisk SRS är ett tredimensionellt kartesiskt SRS med ursprung i jordens centrum. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parametrar för att skapa ett geocentriskt SRS. Parametrarna har rimliga standardvärden, så du behöver bara tilldela några av dem. Om du tilldelar `null` till någon parameter kommer ett standardvärde att användas. |
| [GeographicDatum](./geographicdatum/) | Geografiskt datum relaterar longitud och latitud till en specifik plats på jorden. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Ett geografiskt SRS är ett SRS som är baserat på longitud och latitud. Ett geografiskt SRS kan vara tvådimensionellt eller tredimensionellt. Om ett geografiskt SRS är tredimensionellt är det i själva verket ett sammansatt SRS bestående av ett tvådimensionellt SRS och ett vertikalt SRS. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parametrar för att skapa ett geografiskt SRS. Parametrarna har rimliga standardvärden, så du behöver bara tilldela några av dem. Om du tilldelar `null` till någon parameter kommer ett standardvärde att användas. |
| [IdentifiableObject](./identifiableobject/) | Representerar ett objekt som kan ha EPSG‑kod och namn. |
| [Identifier](./identifier/) | Representerar en identifierare – en referens till en extern beskrivning av ett objekt. Om du skapar ett SRS från WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) motsvarar nyckelordet "AUTHORITY". |
| [LocalDatum](./localdatum/) | Indikerar metod som används för mätningar i lokalt rumsligt referenssystem. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Lokalt SRS relaterar koordinater till ett objekt, inte jorden. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian representerar en meridian där longitud definieras till 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Projicerat SRS är resultatet av att applicera en projektion på ett geografiskt SRS. Ett projicerat SRS kan vara tvådimensionellt eller tredimensionellt. Om ett projicerat SRS är tredimensionellt är det i själva verket ett sammansatt SRS bestående av ett tvådimensionellt projicerat SRS och ett endimensionellt vertikalt SRS. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parametrar för att skapa ett projicerat SRS. Vissa parametrar har standardvärden. Vissa parametrar har rimliga standardvärden, så du inte behöver bara tilldela dem. Om du tilldelar `null` till dessa parametrar kommer ett standardvärde att användas. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) och [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) har inga standardvärden – du måste tilldela ett icke‑`null`‑värde till dessa egenskaper. |
| [Projection](./projection/) | Representerar en projektionmetod med parametrar som omvandlar (longitud, latitud) till (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Rumsligt referenssystem kartlägger koordinater till platser på jorden. Det finns olika typer av SRS, se [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Dessutom, om typen av SRS är geografisk eller projicerad, kan SRS vara sammansatt eller enkel, se [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | Transformation av rumsligt referenssystem omvandlar geometrier från källans rumsliga referenssystem till målens rumsliga referenssystem. |
| [TransformationException](./transformationexception/) | Transformationsundantaget kastas när ett fel uppstår under transformation av koordinat eller under skapande av transformation. |
| [Unit](./unit/) | Representerar mätenhet. |
| [VerticalDatum](./verticaldatum/) | Anger metod som används för vertikala mätningar. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Vertikal SRS är ett endimensionellt SRS som beskriver höjdkordinater. |
## Uppräkning

| Uppräkning | Beskrivning |
| --- | --- |
| [AxisDirection](./axisdirection/) | Axelriktning definierar den riktning som axeln pekar mot. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Representerar ordning av axlar i geocentriskt SRS. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Representerar ordning av axlar i geografiskt SRS. |
| [ParameterType](./parametertype/) | Bestämmer typ av parameter i [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Representerar ordning av axlar i geografiskt SRS. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Representerar typ av rumsligt referenssystem. |


