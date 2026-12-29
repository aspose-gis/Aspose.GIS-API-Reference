---
title: "License.License"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Costruttore di License. Inizializza una nuova istanza di questa classe"
type: docs
weight: 10
url: /it/net/aspose.gis/license/license/
---
## License constructor

Inizializza una nuova istanza di questa classe.

```csharp
public License()
```

## Esempi

In questo esempio, verrà tentato di trovare un file di licenza chiamato MyLicense.lic nella cartella che contiene il componente, nella cartella che contiene l'assembly chiamante, nella cartella dell'assembly di ingresso e poi nelle risorse incorporate dell'assembly chiamante.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

Il file jar del componente:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Vedi anche

* class [License](../)
* namespace [Aspose.Gis](../../license/)
* assembly [Aspose.GIS](../../../)


