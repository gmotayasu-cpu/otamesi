# Make.com 詳細設定ガイド
**「The Mirror & The Model」システム用ワークフロー構築マニュアル**

このガイドでは、Make.com(旧Integromat)を使った自動化ワークフローの構築方法を、初心者向けに詳しく解説します。

---

## 📋 目次
1. [Make.comの基本概念](#makecomの基本概念)
2. [アカウント設定](#アカウント設定)
3. [シナリオ1: 基本分析ワークフロー](#シナリオ1-基本分析ワークフロー)
4. [シナリオ2: 比較分析ワークフロー](#シナリオ2-比較分析ワークフロー)
5. [シナリオ3: 好み分析ワークフロー](#シナリオ3-好み分析ワークフロー)
6. [トラブルシューティング](#トラブルシューティング)

---

## 🎓 Make.comの基本概念

### Make.comとは
「もし〇〇が起きたら、△△する」という自動化ルールを、ブロックを繋げるだけで作れるツール。

### 重要な用語

| 用語 | 意味 | 例 |
|------|------|------|
| **シナリオ(Scenario)** | 1つの自動化ワークフロー | 「文章分析ボット」 |
| **モジュール(Module)** | 1つの処理ブロック | 「Notionからデータ取得」 |
| **接続(Connection)** | 外部サービスとの連携 | Notion、OpenAI |
| **トリガー(Trigger)** | 自動化の起動条件 | 「新しいデータが追加されたら」 |
| **オペレーション(Operation)** | 月の使用回数 | 無料プラン: 1,000回/月 |

### データの流れ

```
トリガー(開始) → 処理1 → 処理2 → 処理3 → 完了
         ↓         ↓        ↓        ↓
      モジュール1  モジュール2 モジュール3 モジュール4
```

各モジュールの出力は、次のモジュールの入力として使える。

---

## 🔧 アカウント設定

### ステップ1: アカウント作成

1. https://www.make.com/en/register にアクセス
2. メールアドレスで登録（またはGoogleアカウント）
3. メール認証を完了
4. プラン選択: 「Free」（無料プラン）を選択

**無料プランの制限:**
- 月1,000オペレーション
- 15分間隔でのスケジュール実行
- 2つのアクティブシナリオ

**目安:** 1日3回の分析実行 × 30日 = 約90オペレーション（余裕あり）

---

### ステップ2: 必要なAPI接続情報の準備

#### 2-1. Notion Integration設定

1. https://www.notion.so/my-integrations にアクセス
2. 「+ 新しいインテグレーション」をクリック
3. 設定:
   - **名前:** 「Make.com連携」
   - **ロゴ:** (任意)
   - **関連付けられたワークスペース:** (あなたのワークスペース)
4. **機能(Capabilities):**
   - ✅ コンテンツを読む(Read content)
   - ✅ コンテンツを挿入(Insert content)
   - ✅ コンテンツを更新(Update content)
   - ❌ コメント機能(不要)
5. 「変更を送信」をクリック
6. **Internal Integration Secretをコピー** (これがAPIキー)
   - 形式: `secret_xxxxxxxxxxxxxxxxxxxxx`
   - **重要:** 絶対に他人と共有しないこと

7. 各データベースに接続を追加:
   - 「私の文章」データベースを開く
   - 右上の「...」→「接続」→「Make.com連携」を選択
   - 「お手本文章」「分析結果」も同様に接続

8. **データベースIDを取得**:
   - データベースのページを開く
   - URLをコピー: `https://www.notion.so/xxxxxxxxxxxxx?v=yyyyy`
   - データベースID = `xxxxxxxxxxxxx`の部分（32文字の英数字）
   - 3つのDBそれぞれのIDをメモ帳に保存:
     ```
     私の文章DB: abc123...
     お手本文章DB: def456...
     分析結果DB: ghi789...
     ```

---

#### 2-2. OpenAI API設定

1. https://platform.openai.com/ にアクセス
2. アカウント作成(またはログイン)
3. 右上のアカウントメニュー → 「API keys」
4. 「+ Create new secret key」をクリック
5. 名前: 「Make.com用」
6. **APIキーをコピー** (1度しか表示されない!)
   - 形式: `sk-proj-xxxxxxxxxxxxxxxxxxxxx`
   - メモ帳に保存

7. **課金設定** (必須):
   - 左メニュー「Settings」→「Billing」
   - 「Add payment method」でクレジットカード登録
   - 「Usage limits」で上限設定を推奨:
     - Monthly budget: $10 (月1,000円相当)
   - これで従量課金が有効化される

**料金目安:**
- GPT-4o-mini:
  - 入力 $0.150 / 1M tokens
  - 出力 $0.600 / 1M tokens
- 1回の分析(約2,000トークン): 約$0.0015 = 約0.2円
- 月100回分析しても約20円

---

## 🤖 シナリオ1: 基本分析ワークフロー

**目的:** 「私の文章」DBに新しい記事が追加されたら、自動でAI分析を実行し、結果を「分析結果」DBに保存する。

**実行頻度:** 1日1回(毎朝9時)

**オペレーション消費:** 1回の実行で約5オペレーション

---

### ステップ1.1: 新規シナリオ作成

1. Make.comのダッシュボードで「Create a new scenario」
2. シナリオ名: 「文章自動分析ボット」
3. 空白のキャンバスが表示される

---

### ステップ1.2: モジュール1 - トリガー設定

**目的:** 「分析済み」がチェックされていない記事を検出

1. 中央の「+」ボタンをクリック
2. 検索欄に「Notion」と入力
3. 「Notion」アプリを選択
4. アクション一覧から「Search Objects」を選択
   - (注: 「Watch Database Items」はリアルタイム検知、「Search Objects」は定期チェック)

5. **接続設定:**
   - 「Create a connection」をクリック
   - Connection name: 「Notion接続」
   - Internal Integration Token: (先ほどコピーしたNotion API Key)
   - 「Save」

6. **モジュール設定:**
   - **Database ID:** (「私の文章」のデータベースID)
     - 貼り付けた後、ドロップダウンからDB名が表示されればOK
   - **Filter:**
     - 「Add filter」をクリック
     - Property: 「分析済み」を選択
     - Condition: 「Does not equal」
     - Value: 「true」
   - **Sort:**
     - Property: 「作成日」
     - Direction: 「Descending」(新しい順)
   - **Limit:** 1
     - (1回の実行で1件だけ処理)

7. 「OK」で保存

**テスト実行:**
- モジュールを右クリック→「Run this module only」
- 成功すると、取得したデータが表示される
- データが空の場合: 「私の文章」DBに「分析済み=未チェック」の記事を追加してから再実行

---

### ステップ1.3: モジュール2 - 記事本文取得

**目的:** モジュール1で取得したページIDから、本文を取得

1. モジュール1の右側の「+」をクリック
2. 「Notion」→「Get a Page Content」を選択
3. Connection: (既存の接続を選択)
4. **設定:**
   - **Page ID:**
     - テキスト欄をクリック→モジュール1の出力から「1. id」を選択
     - 表記: `{{1.id}}`
   - **Get page content as:** 「Markdown」を選択
     - (AIが読みやすい形式)

5. 「OK」で保存

**確認:**
- モジュール2を単独テスト実行
- 本文が取得できていればOK

---

### ステップ1.4: モジュール3 - AI分析実行

**目的:** OpenAI APIで本文を分析

1. モジュール2の右側の「+」をクリック
2. 検索欄に「OpenAI」と入力
3. 「OpenAI」アプリ→「Create a Chat Completion」

4. **接続設定:**
   - 「Create a connection」
   - Connection name: 「OpenAI接続」
   - API Key: (先ほどコピーしたOpenAI APIキー)
   - 「Save」

5. **モジュール設定:**
   - **Model:** 「gpt-4o-mini」を選択
     - (コスト効率が良い)
   - **Temperature:** 0.7
     - (0=機械的、1=創造的)
   - **Max tokens:** 2000
     - (生成される分析結果の最大長)

6. **Messages配列の設定:**

   **Message 1 (System):**
   - 「Add item」をクリック
   - **Role:** 「System」
   - **Content:** (以下をコピー&ペースト)
   ```
   あなたは経験豊富な文章コーチです。
   ユーザーの文章を以下の5つの観点から分析し、改善点を具体的に指摘してください。

   分析観点:
   1. 語彙の豊かさ
   2. リズムと読みやすさ
   3. 論理構成
   4. 表現の深さ
   5. 感情表現

   各観点について、✅良い点と⚠️改善点を箇条書きで出力してください。
   初心者にもわかりやすく、具体的な例を交えて説明してください。
   ```

   **Message 2 (User):**
   - 再度「Add item」をクリック
   - **Role:** 「User」
   - **Content:**
     - テキスト欄をクリック
     - モジュール2の出力から「2. content」を選択
     - 表記: `{{2.content}}`
     - その前に説明テキストを追加:
     ```
     以下の文章を分析してください:

     {{2.content}}
     ```

7. 「OK」で保存

**テスト実行:**
- モジュール3を単独テスト
- 「choices[] → message → content」に分析結果が表示されればOK

---

### ステップ1.5: モジュール4 - 分析結果を保存

**目的:** AIの分析結果を「分析結果」DBに新規ページとして保存

1. モジュール3の右側の「+」をクリック
2. 「Notion」→「Create a Database Item」

3. **設定:**
   - Connection: (既存の接続)
   - **Database ID:** (「分析結果」のDB ID)

4. **Properties設定:**

   各プロパティを順番に設定:

   **プロパティ1: タイトル(Name)**
   - Property: 「タイトル」(または「Name」)
   - Type: Title
   - Text:
     ```
     {{1.properties.タイトル.title[].plain_text}} の分析結果
     ```
     - (元記事のタイトルを含める)

   **プロパティ2: 分析日**
   - 「Add item」をクリック
   - Property: 「分析日」
   - Type: Date
   - Start: `{{now}}`
     - (現在日時を自動入力)

   **プロパティ3: 対象文章**
   - Property: 「対象文章」
   - Type: Relation
   - Database: 「私の文章」を選択
   - Items:
     - 「Add item」→「Page ID」に `{{1.id}}` を設定

   **プロパティ4: 分析結果**
   - Property: 「分析結果」
   - Type: Rich Text
   - Text: `{{3.choices[].message.content}}`

5. **Content(ページ本文)の設定:**
   - 「Add item」をクリック
   - Type: 「Paragraph」
   - Rich Text:
     ```
     ## 分析対象
     {{1.properties.タイトル.title[].plain_text}}

     ## AI分析結果
     {{3.choices[].message.content}}
     ```

6. 「OK」で保存

---

### ステップ1.6: モジュール5 - 元記事に「分析済み」マークをつける

**目的:** 同じ記事を再度分析しないようにする

1. モジュール4の右側の「+」をクリック
2. 「Notion」→「Update a Database Item」

3. **設定:**
   - Connection: (既存の接続)
   - **Page ID:** `{{1.id}}`
     - (最初に取得した記事のID)

4. **Properties:**
   - 「Add item」をクリック
   - Property: 「分析済み」
   - Type: Checkbox
   - Value: `true` (チェックマークを入れる)

5. 「OK」で保存

---

### ステップ1.7: スケジュール設定

1. シナリオの左側にある「時計アイコン」をクリック
2. 「Schedule setting」を開く
3. **設定:**
   - Run scenario: 「At regular intervals」
   - Interval: 「Every day」
   - Time: 「09:00」(毎朝9時)
   - Timezone: 「(GMT+9:00) Tokyo」

4. 「OK」

---

### ステップ1.8: 全体テスト実行

1. 画面左下の「Run once」ボタンをクリック
2. 各モジュールが順番に実行される
3. 全て緑色のチェックマークが付けばOK
4. Notionで確認:
   - 「分析結果」DBに新しいページが追加されている
   - 元の記事の「分析済み」がチェックされている

**エラーが出た場合:**
- 赤い×マークのモジュールをクリック
- エラーメッセージを読む
- トラブルシューティングセクションを参照

---

### ステップ1.9: シナリオを有効化

1. 画面左下の「スイッチ」ボタンをONにする
2. これで自動実行が開始される
3. 次回は明日の9時に実行される

---

## 🔄 シナリオ2: 比較分析ワークフロー

**目的:** 自分の文章と特定のお手本を比較分析する（手動実行型）

**実行方法:** Notion側からボタンで起動

---

### ステップ2.1: Webhook受信モジュール

1. 新規シナリオ作成: 「お手本比較分析」
2. 「+」→「Webhooks」→「Custom webhook」
3. **設定:**
   - Webhook name: 「Notion手動実行」
   - 「Add」をクリック
   - **Webhook URLが生成される** (例: `https://hook.make.com/xxxxx`)
   - このURLをコピーしておく

4. 「OK」

**Webhookとは:** 外部から「実行してね」と指示を受け取る入口

---

### ステップ2.2: Notion側のボタン設定

(Make.comを一旦離れてNotionへ)

1. 「私の文章」データベースを開く
2. 新しいプロパティを追加:
   - プロパティ名: 「比較分析実行」
   - タイプ: 「チェックボックス」

3. 任意の記事ページを開く
4. 新しいプロパティ追加:
   - プロパティ名: 「比較対象」
   - タイプ: 「リレーション」
   - リンク先: 「お手本文章」DB

5. Notionの右上「...」→「自動化(Automations)」
6. 「+ 新しい自動化」
7. トリガー:
   - 「プロパティが編集されたとき」
   - プロパティ: 「比較分析実行」
   - 条件: 「チェックされた」
8. アクション:
   - 「Webhookに送信」(Notionの有料機能の場合は代替手段あり)
   - URL: (先ほどコピーしたMake.comのWebhook URL)
   - Body:
     ```json
     {
       "page_id": "{{page.id}}",
       "title": "{{page.タイトル}}"
     }
     ```

(注: Notion無料プランではAutomationが制限されているため、代替として Make.comの「Search Objects」を使った方法も可能)

---

### ステップ2.3: データ取得モジュール

1. Webhook の右に「+」
2. 「Notion」→「Get a Page」
3. **設定:**
   - Page ID: `{{1.page_id}}` (Webhookから受信)

4. 次のモジュール: 「Notion」→「Get a Page」(もう1回)
5. **設定:**
   - Page ID:
     ```
     {{2.properties.比較対象.relation[].id}}
     ```
     - (関連付けられたお手本のID)

---

### ステップ2.4: AI比較分析

1. 「OpenAI」→「Create a Chat Completion」
2. **設定:**
   - Model: gpt-4o-mini
   - Messages:
     - **System:**
       ```
       以下の2つの文章を比較し、ユーザーの文章に不足している要素を具体的に指摘してください。
       お手本から学べる表現技法を3つ以上提示してください。
       ```
     - **User:**
       ```
       【ユーザーの文章】
       {{2.content}}

       【お手本の文章】
       {{3.content}}
       ```

---

### ステップ2.5: 結果保存

(シナリオ1と同様に「Create a Database Item」で保存)

---

## 📊 シナリオ3: 好み分析ワークフロー

**目的:** 保存した全てのお手本から、ユーザーの好みを分析（月1回手動実行）

---

### ステップ3.1: トリガー(手動実行)

1. 新規シナリオ: 「私の文章スタイル発見」
2. 「+」→「Webhooks」→「Custom webhook」
   - (または「Tools」→「Manual trigger」)

---

### ステップ3.2: 全お手本を取得

1. 「Notion」→「Search Objects」
2. **設定:**
   - Database ID: (「お手本文章」のDB)
   - Filter:
     - Property: 「分析対象」
     - Equals: true
   - Limit: 50
     - (分析に使うお手本の数)

---

### ステップ3.3: イテレーター

**目的:** 取得した複数のお手本を1つずつ処理

1. 「Tools」→「Iterator」
2. **設定:**
   - Array: `{{2.results[]}}`
     - (モジュール2で取得した全お手本)

---

### ステップ3.4: 各お手本の本文取得

1. 「Notion」→「Get a Page Content」
2. **設定:**
   - Page ID: `{{3.id}}`
   - Format: Markdown

---

### ステップ3.5: 集約

**目的:** バラバラのデータを1つにまとめる

1. 「Tools」→「Text aggregator」
2. **設定:**
   - Source module: (モジュール4を選択)
   - Text:
     ```
     【お手本{{3.i}}】
     タイトル: {{3.properties.タイトル.title[].plain_text}}
     著者: {{3.properties.著者.rich_text[].plain_text}}
     本文:
     {{4.content}}

     ---

     ```
   - Row separator: 改行
   - Group by: (空欄)

---

### ステップ3.6: AI好み分析

1. 「OpenAI」→「Create a Chat Completion」
2. **設定:**
   - Model: gpt-4o-mini (または gpt-4o でより詳細に)
   - Messages:
     - **System:** (プロンプトテンプレート集の「3-B: 詳細ペルソナ分析版」を使用)
     - **User:**
       ```
       以下は、ユーザーが保存したお手本文章のリストです:

       {{5.text}}
       ```

---

### ステップ3.7: 結果保存

1. 「Notion」→「Create a Page」
2. **設定:**
   - Parent: (専用ページまたは「分析結果」DB)
   - Title: 「私の文章スタイル分析 - {{formatDate(now, "YYYY-MM-DD")}}」
   - Content:
     ```
     {{6.choices[].message.content}}
     ```

---

## 🔧 トラブルシューティング

### よくあるエラーと解決方法

#### エラー1: 「Invalid Database ID」

**原因:** データベースIDが正しくない

**解決方法:**
1. Notion側でDB IDを再確認
2. Make.comのモジュールで再入力
3. データベースに Integration を接続しているか確認

---

#### エラー2: 「Property not found」

**原因:** 指定したプロパティ名が存在しない

**解決方法:**
1. Notionでプロパティ名を正確に確認(大文字小文字も区別)
2. プロパティタイプが正しいか確認
3. Make.comで「Remap」して正しいプロパティを選択

---

#### エラー3: 「Rate limit exceeded」(OpenAI)

**原因:** APIの利用制限に達した

**解決方法:**
1. OpenAIのダッシュボードで使用状況確認
2. 短時間に大量実行していないか確認
3. 数分待ってから再実行

---

#### エラー4: 「Insufficient quota」(OpenAI)

**原因:** クレジット残高不足

**解決方法:**
1. OpenAIのBilling設定で残高確認
2. 支払い方法を追加/更新
3. Usageタブで過去の使用量を確認

---

#### エラー5: 「Token limit exceeded」

**原因:** 1回のリクエストで送るテキストが長すぎる

**解決方法:**
1. モジュール設定で「Max tokens」を増やす(最大16,000)
2. または、入力テキストを短くする(要約機能を間に挟む)
3. より大きなモデル(gpt-4o)に変更

---

#### エラー6: モジュールが灰色でスキップされる

**原因:** フィルター条件に合うデータがない

**解決方法:**
1. Notion側でデータを確認
2. フィルター条件を見直す
3. テストデータを追加して再実行

---

### デバッグの基本手順

1. **エラー箇所の特定:**
   - 赤い×マークのモジュールをクリック
   - 「Output」タブでエラーメッセージを読む

2. **入力データの確認:**
   - 前のモジュールの「Output」を確認
   - 期待したデータが渡されているか

3. **1モジュールずつテスト:**
   - 右クリック→「Run this module only」
   - 問題のあるモジュールだけを単独実行

4. **接続の再認証:**
   - モジュールの「Change」→「Reconnect」
   - APIキーを再入力

---

## 💡 最適化のTips

### オペレーション数の節約

1. **不要なモジュールを削除:**
   - 例: 中間データ保存が不要なら省く

2. **フィルターを活用:**
   - 「Filter」モジュールで不要なデータを早めに除外
   - 例: 文字数が100文字以下の記事は分析しない

3. **バッチ処理:**
   - 1時間ごとではなく、1日1回にまとめる

### 実行速度の向上

1. **並列処理:**
   - 独立した処理は「Router」モジュールで並列化

2. **軽量モデルの使用:**
   - 簡単な分析は gpt-4o-mini
   - 重要な分析だけ gpt-4o

### エラーハンドリング

1. **Error handler の追加:**
   - モジュールを右クリック→「Add error handler」
   - エラー時に通知を送る、ログを保存する等

2. **リトライ設定:**
   - モジュール設定→「Advanced settings」
   - Max number of retries: 3

---

## 📊 運用モニタリング

### 使用状況の確認

1. **Make.com側:**
   - ダッシュボード→「Operations」
   - 月の消費量を確認
   - グラフで使用傾向を把握

2. **OpenAI側:**
   - https://platform.openai.com/usage
   - 日別の使用量とコストを確認

3. **Notion側:**
   - 「分析結果」DBの件数を確認
   - 月に何回分析しているかを把握

---

## 🎓 次のステップ

基本の3シナリオが動いたら:

1. **プロンプトの改善:**
   - 分析結果を読んで、指示を追加
   - プロンプトテンプレート集を活用

2. **通知機能の追加:**
   - 分析完了時にメール/Slackで通知
   - Make.comの「Email」「Slack」モジュールを追加

3. **定期レポート:**
   - 週次で「今週分析した記事まとめ」を自動生成
   - Aggregatorモジュールで集計

4. **A/Bテスト:**
   - 同じ文章を複数のプロンプトで分析
   - 結果を比較して最適なプロンプトを見つける

---

## 📚 参考リソース

- [Make.com 公式ドキュメント](https://www.make.com/en/help/home)
- [Make.com Academy(動画)](https://www.make.com/en/academy)
- [Notion API Reference](https://developers.notion.com/reference)
- [OpenAI API Documentation](https://platform.openai.com/docs)

---

**作成日:** 2025-11-19
**対応システム:** The Mirror & The Model v1.0
**想定対象者:** ノーコード初心者

このガイドに沿って進めれば、プログラミング知識なしで自動化システムを構築できます。
わからないことがあれば、Make.comのコミュニティフォーラムで質問しましょう。
