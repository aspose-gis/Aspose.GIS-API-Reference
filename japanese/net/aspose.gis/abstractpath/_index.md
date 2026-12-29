---
title: "クラス AbstractPath"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.AbstractPath クラス。AbstractPath は、ローカルファイルシステムやリモートファイルストレージ、ZIP アーカイブなど、ファイルシステムに似た環境で一意の場所を指定するクラスの基底クラスです。"
type: docs
weight: 10
url: /ja/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` は、ローカルファイルシステム、リモートファイルストレージ、ZIP アーカイブなど、ファイルシステムに似た環境内で一意の場所を指定するクラスの基底クラスです。

```csharp
public abstract class AbstractPath
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | `AbstractPath` の場所の文字列表現を取得します。 |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | [`Location`](./location/) 文字列のディレクトリ階層を区切るために使用される区切り文字を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | ローカルファイルシステム上の場所を表す `AbstractPath` を作成します。 |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | ストリームから `AbstractPath` を作成します。 |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | この `AbstractPath` と指定されたパスコンポーネントを結合します。 |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | このパスが指すファイルを削除します。 |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | この `AbstractPath` の拡張子を返します。 |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | この `AbstractPath` のファイル名と拡張子を返します。 |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | この `AbstractPath` の拡張子なしのファイル名を返します。 |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | このパスが既存のファイルを指しており、読み取り用に開くことができるかどうかを示す値を取得します。 |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | この`AbstractPath`がディレクトリの場合、その内部にあるパスを返します。 |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | この `AbstractPath` をファイルとして開きます。 |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | ファイル拡張子が指定された値に変更された新しい `AbstractPath` を返します。 |

## 備考

`AbstractPath` は、ローカルファイルシステム上の場所、リモートファイルシステム上の場所、または Azure Blob ストレージのような外部ストレージなどを指定することがあります。場所は、既存または未存在のファイル類似オブジェクト、ディレクトリ類似オブジェクトを指す場合や、所属する環境にとって妥当な他の意味を持つ場合があります。例として、ローカルファイルシステム上の場所を表す `AbstractPath` の継承クラスは、既存のファイルやディレクトリ、あるいはまだ作成されていないファイルシステム上の場所を指すことができます。`Aspose.GIS` で新しいファイルシステム類似のストレージを利用可能にするには、このクラスを継承し、抽象メソッドを実装する必要があります。

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


