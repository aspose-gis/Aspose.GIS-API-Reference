---
title: "AbstractPath.Open"
second_title: "Aspose.GIS för .NET API-referens"
description: "AbstractPath-metod. Öppnar detta AbstractPath som en fil"
type: docs
weight: 120
url: /sv/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Öppnar denna `AbstractPath` som en fil.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| åtkomst | FileAccess | Anger en delmängd av operationer som kan utföras på en Stream. |

### Returvärde

En Stream öppnad med den angivna FileAccess.

## Anmärkningar

Om *access* har flaggan Write satt och filen inte finns, måste en ärvande klass skapa den. Ett `AbstractPath` kan öppnas flera gånger av `Aspose.GIS`. Detta krävs för att läsa en fil oberoende med flera strömmar. Du bör inte cachea resultatet utan i stället returnera en ny Stream varje gång denna metod anropas.

### Se även

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


