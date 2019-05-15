以下のスクリプトを`npm run ○○`で実行することが出来ます。

例：`npm run dev`

| スクリプト   | 実行コマンド                                                                                       | 概要                  |
| :----------- | :------------------------------------------------------------------------------------------------- | :-------------------- |
| dev          | ts-node-dev src/server/app.ts                                                                      | 開発モードで起動      |
| serve        | node build/server/app.js                                                                           | ビルド後の環境で起動  |
| start        | npm run serve                                                                                      | 〃                    |
| build        | npm run build:server && npm run build:client                                                       | ビルド                |
| build:server | tsc && cpx src/server/views/\*.ejs build/server/views && rimraf build/client && rimraf build/types | 〃（サーバー側のみ）  |
| build:client | webpack --config webpack.config.js                                                                 | 〃（フロント側のみ）  |
| lint         | npm run lint:ts && npm run lint:scss                                                               | コードチェック        |
| lint:ts      | eslint src/\*_/_.ts                                                                                | 〃（TypeScript のみ） |
| lint:scss    | stylelint src/\*_/_.scss                                                                           | 〃（Scss のみ）       |
| fmt          | npm run fmt:ts && npm run fmt:scss                                                                 | コードフォーマット    |
| fmt:ts       | prettier-eslint --write src/\*_/_.ts                                                               | 〃（TypeScript のみ） |
| fmt:scss     | prettier-stylelint --write src/\*_/_.scss                                                          | 〃（Scss のみ）       |
| precommit    | lint-staged                                                                                        | Git コミット時用      |
| test         | jest                                                                                               | テスト実行            |