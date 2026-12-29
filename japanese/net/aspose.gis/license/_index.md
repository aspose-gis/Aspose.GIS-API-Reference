---
title: "クラス License"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.License クラス。コンポーネントにライセンスを付与するメソッドを提供します。"
type: docs
weight: 3410
url: /ja/net/aspose.gis/license/
---
## License class

コンポーネントをライセンスするためのメソッドを提供します。

```csharp
public class License
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [License](license/)() | このクラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | コンポーネントにライセンスを付与します。 |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | コンポーネントにライセンスを付与します。 |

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

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


