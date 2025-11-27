# Online Clinic PoC

本リポジトリは、オンライン診療サービスを想定した **LP（ランディングページ）と構想資料** の PoC（Proof of Concept）です。

- 想定サービス：オンライン診療
- 目的：LP の UI / コーディングスキル、サービス理解、要件整理力の可視化

---

## 想定ユーザー

- 患者（予約・問診・診察を受ける）
- 医師（オンライン診療を行う）

---

## 想定する機能構成（概要）

本 PoC は UI のみですが、サービス全体としては次を想定：

- 診察予約（Web フォーム）
- LINE 連携による通知（予約／診察URL送付）
- オンライン診療（Zoom）
- 決済（Stripe：カード / 銀行振込）
- 医師向け管理画面（診察一覧）

---

## ランディングページ（LP）

**ファイル： `/lp/index.html`**

- ヒーローセクション（キャッチコピー、CTA）
- 特長（オンライン診療・専門医・決済）
- 診察の流れ
- フッター & ブランド要素

レスポンシブ対応、UI/UX・CV を意識したデザイン構成。

---

## 技術スタック

- HTML5
- CSS3（シンプルなレイアウト＋レスポンシブ対応）

---

## 今後の拡張予定

- Next.js による SPA 化
- Rails API（予約、診察、決済）の構築
- Zoom / Stripe / LINE API の PoC 実装

---

## 外部連携アーキテクチャサンプル

### 【LINE連携】

```mermaid
flowchart TB

    subgraph User[User]
        U1[LINEでログイン]
        U2[メッセージ受信]
    end

    subgraph Frontend[Next.js]
        F1[LINE認証開始]
    end

    subgraph Backend[Rails]
        R1[認可コード→Token取得]
        R2[ユーザー紐付け更新]
        R3[Messaging APIで通知送信]
        R4[Webhook受信処理]
    end

    subgraph LINE[LINE Platform]
        L1[Login API]
        L2[Messaging API]
        L3[Webhook通知]
    end

    DB[PostgreSQL]

    %% === Login Flow ===
    U1 -->|"ユーザーが<br>LINE Login を選択"| F1
    F1 -->|"LINE 認可エンドポイントへ<br>リダイレクト<br>(client_id, redirect_uri)"| L1
    L1 -->|"認可コードを返却(Authorization Code)"| R1
    R1 -->|"認可コードで Token API を叩き access_token / id_token を取得"| R2
    R2 -->|"userId を元に<br>ユーザー情報を DB 更新"| DB

    %% === Messaging Flow ===
    R3 -->|"LINE Messaging API へ送信(予約完了通知など)"| L2
    L3 -->|"ユーザーからの応答
    友だち追加
    (Webhook Event)"| R4
    R4 -->|"Webhook 内容に応じて<br>ユーザー状態を更新"| R2
```

### 【Stripe連携】

```mermaid
flowchart TB

    %% ========================
    %% User
    %% ========================
    subgraph User["User"]
        U1["支払い操作<br>（カード or 銀行振込）"]
    end

    %% ========================
    %% Frontend
    %% ========================
    subgraph Frontend["Next.js"]
        F1["カード入力<br>（Stripe Elements）"]
        F1b["銀行振込を選択"]
        F2b["振込先情報を画面表示"]
        F2["client_secret を使って決済実行"]
    end

    %% ========================
    %% Backend
    %% ========================
    subgraph Backend["Rails"]
        R1["PaymentIntent 作成API"]
        R1b["銀行振込用のPaymentIntent作成"]
        R2["Webhook受信<br>（カード支払い成功）"]
        R2b["Webhook受信<br>（銀行振込 入金確認）"]
        R3["支払いステータス更新"]
    end

    %% ========================
    %% Stripe
    %% ========================
    subgraph Stripe["Stripe API"]
        S1["PaymentIntent API<br>※Stripeで1回の支払いを<br>管理する状態マシン"]
        S2["Webhook Event<br>（カード決済成功）"]
        S3["Webhook Event<br>（銀行振込 入金完了）"]
    end

    DB["PostgreSQL"]

    %% === Card Payment Flow ===
    U1 -->|"カード決済を選択"| F1
    F1 -->|"決済開始リクエスト"| R1
    R1 -->|"Stripeへ</br>PaymentIntent 作成要求"| S1
    S1 -->|"client_secret を</br>返却"| F2
    F2 -->|"ユーザーがカード情報で</br>決済"| S1

    %% === Bank Transfer Flow ===
    U1 -->|"銀行振込を選択"| F1b
    F1b -->|"銀行振込用</br>PaymentIntent 作成依頼"| R1b
    R1b -->|"Stripeで銀行振込用</br>PaymentIntent生成<br>（振込先口座情報を発行）"| S1
    S1 -->|"振込先銀行/支店/口座番号</br>返却"| F2b

    %% === Webhook (Card) ===
    S2 -->|"支払い成功Webhook"| R2
    R2 -->|"注文/予約の</br>ステータス更新"| R3
    R3 -->|"結果を保存"| DB

    %% === Webhook (Bank Transfer) ===
    S3 -->|"銀行振込 入金完了Webhook"| R2b
    R2b -->|"注文/予約の</br>ステータス更新"| R3

```

### 【Zoom連携】

```mermaid
flowchart TB

    %% ===== User =====
    subgraph User["User（患者）"]
        P1["診察予約"]
        P2["Zoomに参加"]
    end

    %% ===== Doctor =====
    subgraph Doctor["Doctor（医師）"]
        D1["診察確認"]
        D2["Zoomに参加"]
    end

    %% ===== Frontend =====
    subgraph Frontend["Next.js"]
        F1["予約フォーム送信"]
    end

    %% ===== Backend =====
    subgraph Backend["Rails"]
        R1["予約作成処理"]
        R2["Zoomミーティング作成API呼び出し"]
        R3["参加URL保存・通知
        （患者／医師）"]
        R4["Webhook受信（開始／終了）"]
        R5["診察ステータス更新"]
    end

    %% ===== Zoom =====
    subgraph Zoom["Zoom API / ISV"]
        Z1["Create Meeting API"]
        Z2["Webhook（開始／終了）"]
    end

    DB["PostgreSQL"]

    %% === Reservation → Meeting Creation ===
    P1 -->|"患者が予約を行う"| F1
    F1 -->|"予約データをRailsへ送信"| R1
    R1 -->|"Zoomミーティング作成要求"| R2
    R2 -->|"Create meeting API
    呼び出し"| Z1
    Z1 -->|"ミーティングURL返却"| R3
    R3 -->|"URLをDB保存</br>患者／医師へ通知"| DB

    %% === Doctor Confirmation ===
    R3 -->|"参加URLを</br>通知"| D1

    %% === Meeting Start / End Webhook ===
    Z2 -->|"Zoomが開始/終了イベント送信"| R4
    R4 -->|"イベント解析"| R5
    R5 -->|"診察ステータスを更新"| DB

    %% === Join Meeting ===
    R3 -->|"患者：参加URL受け取り"| P2
    R3 -->|"医師：参加URL受け取り"| D2

```