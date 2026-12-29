---
title: "クラス MultiStreamPath"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.MultiStreamPath クラス。このクラスは複数のファイルを含むフォーマットで動作します。"
type: docs
weight: 3430
url: /ja/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

このクラスは、複数のファイルを含む形式と連携します。

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | `MultiStreamPath` のインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | `AbstractPath` の場所の文字列表現を取得します。 |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | [`Location`](./location/) 文字列のディレクトリ階層を区切るために使用される区切り文字を取得します。 |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | ファイル名にマッピングされた実際のストリームの集合です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | この [`AbstractPath`](../abstractpath/) と指定されたパスコンポーネントを結合します。 |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | このパスが指すファイルを削除します。 |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | オブジェクトとその内容を破棄します。 |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | この[`AbstractPath`](../abstractpath/)の拡張子を返します。 |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | この[`AbstractPath`](../abstractpath/)のファイル名と拡張子を返します。 |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | この[`AbstractPath`](../abstractpath/)の拡張子なしのファイル名を返します。 |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | このパスが既存のファイルを指しており、読み取り用に開くことができるかどうかを示す値を取得します。 |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | この`AbstractPath`がディレクトリの場合、その内部にあるパスを返します。 |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | データにアクセスするためのパスとして、オープンストリーミングのマルチファイル形式のセットを抽象化します。 |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | 指定された値にファイル拡張子を変更した新しい[`AbstractPath`](../abstractpath/)を返します。 |

### 関連項目

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


