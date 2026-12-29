---
title: "License.License"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "License コンストラクタ。 このクラスの新しいインスタンスを初期化します。"
type: docs
weight: 10
url: /ja/net/aspose.gis/license/license/
---
## License constructor

このクラスの新しいインスタンスを初期化します。

```csharp
public License()
```

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出しアセンブリが含まれるフォルダー、エントリアセンブリのフォルダー、そして呼び出しアセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンスファイルを検索しようとします。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

コンポーネントの JAR ファイル:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### 関連項目

* class [License](../)
* namespace [Aspose.Gis](../../license/)
* assembly [Aspose.GIS](../../../)


