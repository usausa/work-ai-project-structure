# Smart.Data.Accessor

| 項目 | 内容 |
|---|---|
| ID | data-1 |
| 分類 | data |
| 関連 | data-2(2-way SQL 外部ファイル) / data-3(接続・方言・トレース) / namespace-1(`Accessors`) / namespace-5(モデルサフィックス) / guideline-2(非同期作法) |

## 目的

データアクセス層は Smart.Data.Accessor で構築する。

- **interface + 属性 + 外部 SQL の宣言だけでアクセサが完成する**(実装はソースジェネレータが生成し、手書きしない)
- 接続の開閉・コマンド組み立て・パラメータバインド・マッピングのボイラープレートを書かない
- SQL は外部ファイル(data-2)に置き、C# 側は型付きのシグネチャのみを持つ

## 標準形

### アクセサ interface

`Accessors/` に `[DataAccessor]` を付けた **interface のみ**を宣言する。実装クラスは書かない。

```csharp
namespace Template.Accessors;

using Template.Models.Entity;

[DataAccessor]
public interface IDataAccessor
{
    [Execute]
    void Create();

    [ExecuteScalar]
    ValueTask<int> CountAsync(string? name);

    [Query]
    ValueTask<List<DataEntity>> QueryPageAsync(string? name, int offset, int size);

    [QueryFirstOrDefault]
    ValueTask<DataEntity?> QueryAsync(long id);

    [ExecuteScalar]
    ValueTask<long> InsertAsync(string name, int value, DateTime createdAt);

    [Execute]
    ValueTask<int> UpdateAsync(long id, string name, int value);

    [Execute]
    ValueTask<int> DeleteAsync(long id);
}
```

### 属性の使い分け

| 属性 | 用途 | 戻り値の型 |
|---|---|---|
| `[Query]` | 複数行の SELECT | `ValueTask<List<T>>` / `IAsyncEnumerable<T>` |
| `[QueryFirstOrDefault]` | 1行取得(存在しない場合は null) | `ValueTask<T?>` |
| `[ExecuteScalar]` | スカラ値(COUNT・採番値の取得) | `ValueTask<int>` / `ValueTask<long>` 等 |
| `[Execute]` | INSERT / UPDATE / DELETE / DDL | `ValueTask<int>`(影響行数) |
| `[Insert]` | エンティティ挿入(SQL 自動生成) | `ValueTask` |

### Service からの利用

`IAccessorResolver<T>` を注入し、**コンストラクタで `.Accessor` を取り出してフィールドに保持する**。メソッド毎に Resolver を触らない。

```csharp
namespace Template.Services;

using Template.Accessors;
using Template.Models.Entity;

public sealed class DataService
{
    private readonly IDataAccessor dataAccessor;

    public DataService(IAccessorResolver<IDataAccessor> dataAccessor)
    {
        this.dataAccessor = dataAccessor.Accessor;
    }

    public ValueTask<DataEntity?> QueryAsync(long id) =>
        dataAccessor.QueryAsync(id);

    public ValueTask<List<DataEntity>> QueryPageAsync(string? name, int offset, int size) =>
        dataAccessor.QueryPageAsync(name, offset, size);
}
```

### 戻り値の型

- 非同期メソッドの戻り値は `ValueTask` を基本とする(guideline-2)
- 一覧は `ValueTask<List<T>>`。大量データを逐次処理する場合のみ `IAsyncEnumerable<T>` を使う

```csharp
[Query]
IAsyncEnumerable<DataEntity> QueryAllAsync();
```

## 配置ルール

| 対象 | 場所 |
|---|---|
| アクセサ interface | `Accessors/`(複数形。namespace-1) |
| SQL ファイル | `Accessors/Sql/<Interface>.<Method>.sql`(data-2) |
| 結果エンティティ | `Models/Entity` の `*Entity`、SELECT 結果専用は `*View`(namespace-5) |
| SQL 引数オブジェクト | `Models/Parameter` の `*Parameter`(namespace-5) |
| DI 登録・接続構成 | ホスト側の `AddDataAccessor()` + `IDbProvider`(data-3) |

## バリエーションと使い分け

- 引数が多い検索条件は個別引数ではなく `*Parameter` クラス(namespace-5)にまとめて受ける
- テーブル1本の CRUD はエンティティ + `[Insert]` 等の SQL 自動生成で済ませ、SELECT や複雑な更新のみ外部 SQL(data-2)を書く
- 同期メソッド(`void` / `int` 戻り)はテーブル生成などの起動時処理に限定し、業務処理は非同期とする

## アンチパターン

- アクセサの実装クラスを手書きする — 宣言と SQL だけで完結させる。手続きが必要な処理は Service 側に置く
- ADO.NET / 生 SQL 文字列の直書きが Service に散在する — データアクセスの入口をアクセサに一本化する
- メソッド呼び出しの度に `IAccessorResolver<T>.Accessor` を参照する — コンストラクタで取り出して保持する
- アクセサに業務判断を持たせる — 分岐・組み合わせは Service / Usecase(namespace-6)の仕事。アクセサは SQL 実行の型付き境界に徹する
- 一覧を `Task<IEnumerable<T>>` 等の曖昧な型で返す — 実体は `List<T>`、ストリームは `IAsyncEnumerable<T>` と明示する
