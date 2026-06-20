# 用語
## Value
- 値
- 型の定義内であれば自由な値を取れる

## Value Object
- 値を格納するオブジェクト
- IDなどの一意性を持たないため、全ての属性が完全に同じであれば同じ値オブジェクトとして扱う
- 一度生成されたら値が不変である

## Entity
- IDなどの一意性を持つため、IDさえ等しければ同じEntityとして扱う
- 値が可変である


# 階層
## Domain
- EntityやValue Objectの定義(entity, value_object)
- 単一のEntityやValue Objectの責務ではないが、EntityやValue Objectに対して行う処理(domain_service)
- Entityの永続化処理(DBへの保存などいわゆるCRUD)のinterface定義(実装はInfrastructure層)(repository)

## Application
- 特定の業務ロジックのカプセル化(usecase)
- API Gateway(APIクライアントのinterface)定義(gateway)

## Presentation (Interface Adapters)
- リクエストのルーティング(router)
- HTTPリクエストの解析・パラメータ取得・UseCase呼び出し・HTTPレスポンス生成(controller)

## Infrastructure
- Domain層で定義したinterfaceの、DB個別の振る舞い定義(クリーンアーキテクチャの場合はInterface Adapters層)
- APIリクエスト・レスポンスの定義(pb.goなど)(クリーンアーキテクチャの場合はFrameworks & Drivers層)
- APIクライアントの実装(クリーンアーキテクチャの場合はInterface Adapters層)

## 備考
- クリーンアーキテクチャでは業務ルール(Entities/Use Cases)が技術詳細(Interface Adapters/Frameworks & Drivers)に依存しないことが最重要である
- Interface Adaptersは外部技術を使って業務ロジックとの橋渡しをする層なので、Frameworks & Driversへの依存はむしろ前提である
- 実際はInterface AdaptersとFrameworks & Driversを厳密に分けず、Infrastructureにまとめることが多い

# 参考
- [ValueObjectが難しいのではなく、valueが難しいだけ](https://qiita.com/saitofjp/items/f24a39e141bad7ffa526)
- [エンティティ (Entity)｜【DDD入門】TypeScript × ドメイン駆動設計ハンズオン](https://zenn.dev/yamachan0625/books/ddd-hands-on/viewer/chapter9_entity)
- [ざっくりDDD・クリーンアーキテクチャにおける各層の責務を理解したい①（ドメイン層・ユースケース層編）](https://qiita.com/kotobuki5991/items/22712c7d761c659a784f)
- [DDDをざっくり理解してみる②　～ドメインサービスとリポジトリ編～](https://qiita.com/2san/items/b52c0828e1fec03ebed1)
- [ざっくりDDD・クリーンアーキテクチャにおける各層の責務を理解したい②（インフラストラクチャ層・プレゼンテーション層編）](https://qiita.com/kotobuki5991/items/978995dc3e605e29aec2)
- [レイヤードアーキテクチャ入門：Controller・Service・Repository の責務を整理する](https://qiita.com/t_maki/items/01dd000a12440e9aaf1f)