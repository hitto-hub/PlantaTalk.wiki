## 1. 実装されている機能一覧

1. **データモデル・永続化**

   * `wetness_value`／`temperature_value`／`humidity_value`：土壌湿度・温度・湿度の時系列データ
   * `water_supply`：給水ログ
   * `watering_regular`：定期水やりスケジュール
   * `instructions`：給水指示記録
   * `addresses`：デバイス（住所）管理

2. **ユーティリティ関数**

   * `get_timestamp()`：ISO タイムゾーン付きタイムスタンプ生成
   * `address_exists()`：アドレス存在チェック
   * `get_minimum_free_address()`：最小の空きアドレス取得

3. **HTTP API（Flask）**

   * **アドレス操作**

     * `GET  /api/addresses`：全アドレス取得
     * `POST /api/addresses`：新規アドレス配布
     * `GET  /api/addresses/<address>`／`<name>`：個別取得
     * `PUT  /api/addresses/<address>`：名称変更
     * `DELETE /api/addresses/<address>`：削除（関連データも消去）
   * **センサーデータ操作**

     * `GET  /api/{wetness,temperature,humidity}_value[/*]`：全件・住所別・最新・件数取得
     * `POST /api/{wetness,temperature,humidity}_value/<address>`：値登録
   * **給水ログ操作**

     * `GET  /api/supply[/*]`：全件・住所別・最新・件数取得
     * `POST /api/supply/<address>`：給水イベント記録
   * **給水指示操作**

     * `GET  /api/instructions[/*]`：全件・住所別・最新取得
     * `POST /api/instructions/<address>`：手動給水指示
   * **定期スケジュール操作**

     * `GET    /api/watering_regular[/*]`：全件・住所別取得
     * `POST   /api/watering_regular/<address>`：スケジュール登録
     * `DELETE /api/watering_regular/<address>`：スケジュール削除
   * **ダッシュボード/UI**

     * `GET /`：Plotly.js を使った HTML グラフ表示フォーム

4. **定期実行（APScheduler）**

   * 毎分起動 → `watering_regular` を走査し、時刻・曜日一致時に `instructions` を自動登録

5. **コンテナ化**

   * `Dockerfile`：Python 3.10 環境での依存インストール

---

## 2. 機能分割案

| 機能カテゴリ                  | MQTT ゲートウェイ側     | API サーバー側        |
| ----------------------- | ---------------- | ---------------- |
| **MQTT ブローカー接続・再接続管理**  | ◯                | ✗                |
| **センサーデータ購読（サブスクライブ）**  | ◯                | ✗                |
| **受信メッセージ→API サーバー転送**  | ◯                | ✗                |
| **制御コマンド（給水指示）のパブリッシュ** | ◯                | ✗（トリガーのみ）        |
| **トピック設計・QoS・ルーティング**   | ◯                | ✗                |
| **HTTP REST API**       | ✗                | ◯                |
| **ビジネスロジック・バリデーション**    | ✗                | ◯                |
| **DB モデル＆永続化**          | ✗                | ◯                |
| **定期スケジュール実行（APS）**     | ✗                | ◯                |
| **Web ダッシュボード（Plotly）** | ✗                | ◯                |
| **環境変数管理 (.env)**       | ◯（MQTT URL／認証設定） | ◯（DB URI／API 設定） |
| **ログ出力**                | ◯（接続・メッセージログ）    | ◯（アプリ動作ログ）       |
| **Docker イメージ**         | ◯（独立イメージ化）       | ◯（独立イメージ化）       |

---

### 3. 分割のメリットとフロー例

1. **MQTT ゲートウェイ**

   * デバイスとの疎結合を保ち、メッセージの受発信に特化
   * サーバー側障害時でもキューイングや再接続処理をローカルに保持可能

   **動作イメージ**

   * `mosquitto` 等ブローカーに接続 → `device/+/wetness` など購読
   * 受信時に JSON→HTTP で `POST /api/wetness_value/<address>`
   * API サーバーからの給水指示発行検知 → `device/<address>/control` トピックにパブリッシュ

2. **API サーバー**

   * データ永続化・整合性保証・ビジネスロジックを一手に引き受け
   * HTTP→DB→スケジューラー→内部テーブル更新（`instructions`）
   * 更新検知は Polling／Webhook／メッセージキューでゲートウェイへ通知

分離のメリット

* **スケーラビリティ**：MQTT トラフィックが増えても API レイヤーに影響しない
* **保守性**：各サービスの責務が明確化し、独立デプロイや言語変更が容易
* **障害切り分け**：通信系・業務系のログ・監視を分けて運用可能
