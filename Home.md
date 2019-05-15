# Express テンプレート

## 概要

Express + TypeScript ベースの開発テンプレートになります

主な構成

- サーバー側　 → 　 Express + Sequelize(MySQL)
- フロント側　 → 　 jQuery + SCSS + Webpack

## 使い方

本リポジトリを取得し、npm install して使用してください  
npm-scripts に関しては[wiki](https://github.com/digitalstage/ExpressPlate/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E4%B8%80%E8%A6%A7%EF%BC%88npm-scripts%EF%BC%89)を参照してください

※DB を扱う場合は src/server/config/db.ts の設定を変えてください

## 動作環境

```
node v8.11.3
npm v5.6.0
```

※基本的に node v8 以降であれば動くかと思いますが v12 は怪しいです
