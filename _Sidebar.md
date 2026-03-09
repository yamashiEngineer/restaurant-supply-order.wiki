# 📖 プロジェクト・ポータル

本リポジトリの設計思想、学習目標、および品質担保のためのテスト実施結果をこちらで管理しています。

---

## 📝 1. プロジェクト基本情報
システムの目的や、開発のベースとなった設計書についてはこちらをご覧ください。

* [📄 **システム概要**](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E6%A6%82%E8%A6%81)
    * 開発背景（飲食店の現場経験）、技術的な学習目標、技術スタックの紹介
* [📐 **設計書一覧**](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E8%A8%AD%E8%A8%88%E6%9B%B8%E4%B8%80%E8%A6%A7)
    * 基本設計、エンティティ構成、画面設計等

---

## 🛠️ 2. テスト実施報告 (Quality Assurance)
Javaエンジニアとしてのコーディング品質を証明するため、二段構えのテストを実施済みです。

### 🧪 単体テスト (Unit Test)
* [✅ **単体テスト実行結果**](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88)
    * JUnit 5 / Mockitoを用い、サービス層における主要ロジック（発注管理、ステータス遷移、認証処理）の正確性を検証。

### 🔗 結合テスト (Integration Test)
* [📊 **結合テスト概要・計画書**](https://github.com/yamashiEngineer/restaurant-supply-order/wiki)
    * 画面からデータベースまでを通した、実業務シナリオに基づく検証。

#### 📦 A. 発注機能
* [[A-1] 新規発注の整合性](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88A%E2%80%901%EF%BC%89)
* [[A-2] 既存備品の再発注](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88A%E2%80%902%EF%BC%89)

#### ⚠️ B. 入力チェック
* [[B-1] 不正値入力の遮断](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88B%E2%80%901%EF%BC%89)

#### 🔐 C. 権限・認可制御 (Authorization)
* [[C-1] 本部権限の表示確認](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88C%E2%80%901%EF%BC%89)
* [[C-2] 店舗権限の非表示確認](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88C%E2%80%902%EF%BC%89)
* [[C-3] ステータス履歴の連動](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88C%E2%80%903%EF%BC%89)

#### 👤 D. アカウント管理
* [[D-1] パスワード変更/認証](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88D%E2%80%901%EF%BC%89)
* [[D-2] 不一致時のバリデーション](https://github.com/yamashiEngineer/restaurant-supply-order/wiki/%E7%B5%90%E5%90%88%E3%83%86%E3%82%B9%E3%83%88%EF%BC%88D%E2%80%902%EF%BC%89)

---

## 💻 3. 開発リソース
* [**GitHub Repository**](https://github.com/yamashiEngineer/restaurant-supply-order)
    * ソースコード、環境構築手順、および利用技術の詳細はリポジトリのREADMEをご覧ください。



---