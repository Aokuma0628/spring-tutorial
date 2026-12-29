# Repository Guidelines

## プロジェクト構成

Java 21、Spring Boot、Gradle を使った Spring MVC のチュートリアルです。依存関係とビルド設定は `build.gradle`、プロジェクト名は `settings.gradle` で管理します。

| パス | 役割 |
| --- | --- |
| `src/main/java/tutorial/` | 起動クラス `TutorialApplication` とアプリケーションコード |
| `src/main/java/tutorial/controller/` | HTTP コントローラ。`HelloController` が `GET /` を処理 |
| `src/main/resources/application.properties` | アプリケーション設定 |
| `src/test/java/tutorial/` | 本体と対応するパッケージ構成のテスト |
| `gradle/wrapper/` | Gradle Wrapper の設定 |
| `build/` | 生成物とテスト結果。コミット対象外 |

## ビルド・テスト・開発コマンド

Java 21 を用意し、リポジトリのルートから Gradle Wrapper を実行してください。Windows では `./gradlew` を `gradlew.bat` に置き換えます。

| コマンド | 用途 |
| --- | --- |
| `./gradlew bootRun` | アプリケーションをローカル起動 |
| `./gradlew build` | コンパイル、テスト、成果物の生成 |
| `./gradlew test` | 全テストの実行 |
| `./gradlew test --rerun-tasks` | キャッシュ済みのタスクも含めてテストを再実行 |
| `./gradlew test --tests tutorial.controller.HelloControllerTests` | コントローラのテストのみ実行 |

初回実行には Gradle と依存ライブラリのダウンロードが必要です。

## コーディング規約

Java は既存コードに合わせてスペース4個でインデントし、波括弧の開始を宣言と同じ行に置きます。クラス名は `UpperCamelCase`、メソッドと変数は `lowerCamelCase`、パッケージ名は小文字にします。コードは `tutorial` 配下に配置し、コントローラ名は `HelloController` のように役割を示してください。

フォーマッタや静的解析ツールは設定されていません。既存の書式を維持し、無関係な整形を混ぜないでください。

## テスト方針

JUnit Jupiter と Spring Boot Test を使用し、HTTP の振る舞いは MockMvc で検証します。既存のコントローラテストは `@SpringBootTest` と `@AutoConfigureMockMvc` を使用しています。

テストクラス名は `HelloControllerTests` のように `Tests` で終え、対象と同じパッケージに配置します。エンドポイントの変更時はステータスコードとレスポンス本文を検証してください。数値によるカバレッジ基準は未設定です。結果は `build/reports/tests/test/index.html` で確認できます。

## コミット・プルリクエスト

既存履歴は `add : コントローラクラスの追加` など、日本語の短い説明を使用しています。新しいコミットは現在の作業ルールに従い、作業ブランチでは `add #7: コントローラを追加` の形式にします。`main` と `develop` への直接コミットでは Issue 番号を省略できます。必要な番号が不明な場合は推測せず確認してください。

ブランチ名は `feature/#7_hello_endpoint` のように Issue 番号と作業内容を含めます。PR には目的、変更内容、関連 Issue、実行したテストと結果を記載し、画面変更がある場合はスクリーンショットを添付してください。

## エージェントの作業ルール

新しい依頼では目的・範囲・進め方を確認し、回答が必要な事項は返答を待ってから進めます。チャットは日本語の分かりやすい武士言葉を使い、絵文字を交えてください。ファイル内では絵文字と太字を避け、Markdown の見出しは `###` までにします。
