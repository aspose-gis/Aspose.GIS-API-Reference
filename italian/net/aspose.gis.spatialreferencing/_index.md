---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Il namespace Aspose.Gis.SpatialReferencing fornisce classi per lavorare con i riferimenti spaziali e i sistemi di coordinate di riferimento."
type: docs
weight: 750
url: /it/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` namespace fornisce classi per lavorare con riferimenti spaziali (sistemi di riferimento delle coordinate).

## Classi

| Classe | Descrizione |
| --- | --- |
| [Axis](./axis/) | Un asse descrive una dimensione del SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Classe che contiene i parametri della formula Bursa-Wolf per trasformare a un altro datum. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Il SRS composto unisce due SRS sottostanti, nessuno dei quali può essere composto. |
| [Ellipsoid](./ellipsoid/) | L'ellissoide rappresenta un ellissoide, che approssima la Terra. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Il SRS geocentrico è un SRS cartesiano tridimensionale con origine al centro della Terra. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Parametri per creare un SRS geocentrico. I parametri hanno valori predefiniti ragionevoli, quindi dovrai assegnarne solo alcuni. Se assegni `null` a qualsiasi parametro, verrà utilizzato un valore predefinito. |
| [GeographicDatum](./geographicdatum/) | Il datum geografico collega longitudine e latitudine a un luogo particolare sulla Terra. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Un SRS geografico è un SRS basato su longitudine e latitudine. Un SRS geografico può essere bidimensionale o tridimensionale. Se il SRS geografico è tridimensionale, allora è in realtà un SRS composto da un SRS bidimensionale e un SRS verticale. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Parametri per creare un SRS geografico. I parametri hanno valori predefiniti ragionevoli, quindi dovrai assegnarne solo alcuni. Se assegni `null` a qualsiasi parametro, verrà utilizzato un valore predefinito. |
| [IdentifiableObject](./identifiableobject/) | Rappresenta un oggetto che potrebbe avere un codice EPSG e un nome. |
| [Identifier](./identifier/) | Rappresenta un identificatore - un riferimento a una descrizione esterna di un oggetto. Se crei un SRS da WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) corrisponde alla parola chiave "AUTHORITY". |
| [LocalDatum](./localdatum/) | Indica il metodo utilizzato per le misurazioni nel sistema di riferimento spaziale locale. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Il SRS locale riguarda coordinate relative a qualche oggetto, non alla Terra. |
| [PrimeMeridian](./primemeridian/) | Il PrimeMeridian rappresenta un meridiano al quale la longitudine è definita 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Il SRS proiettato è il risultato dell'applicazione di una proiezione a un SRS geografico. Un SRS proiettato può essere bidimensionale o tridimensionale. Se il SRS proiettato è tridimensionale, allora è in realtà un SRS composto da un SRS proiettato bidimensionale e un SRS verticale unidimensionale. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Parametri per creare un SRS proiettato. Alcuni dei parametri hanno valori predefiniti. Alcuni parametri hanno valori predefiniti ragionevoli, quindi non devi assegnare solo questi. Se assegni `null` a tali parametri, verrà utilizzato un valore predefinito. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) e [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) non hanno valori predefiniti – devi assegnare un valore non `null` a queste proprietà. |
| [Projection](./projection/) | Rappresenta un metodo di proiezione con parametri, che trasforma (longitudine, latitudine) in (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Il sistema di riferimento spaziale mappa le coordinate a luoghi sulla Terra. Esistono diversi tipi di SRS, vedi [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). Inoltre, se il tipo di SRS è Geographic o Projected, il SRS può essere composto o singolo, vedi [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | La trasformazione del sistema di riferimento spaziale trasforma le geometrie dal sistema di riferimento spaziale di origine a quello di destinazione. |
| [TransformationException](./transformationexception/) | L'eccezione di trasformazione viene sollevata quando si verifica un errore durante la trasformazione della coordinata o durante la creazione della trasformazione. |
| [Unit](./unit/) | Rappresenta l'unità di misura. |
| [VerticalDatum](./verticaldatum/) | Indica il metodo utilizzato per le misurazioni verticali. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Il SRS verticale è un SRS monodimensionale che descrive le coordinate di altezza. |
## Enumerazione

| Enumerazione | Descrizione |
| --- | --- |
| [AxisDirection](./axisdirection/) | La direzione dell'asse definisce la direzione verso cui l'asse è orientato. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Rappresenta l'ordine degli assi nel SRS geocentrico. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Rappresenta l'ordine degli assi nel SRS geografico. |
| [ParameterType](./parametertype/) | Determina il tipo di parametro in [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Rappresenta l'ordine degli assi nel SRS geografico. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Rappresenta il tipo di sistema di riferimento spaziale. |


