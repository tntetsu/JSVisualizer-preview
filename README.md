# JSVisualizer-preview

JS の新しいエンジン（パーサーは Lezer、評価器はジェネレーター＋トランポリン。本物の Node に合わせて作り直したもの）で動く JSVisualizer の画面の、試しの公開です。

- 画面：<https://tntetsu.github.io/JSVisualizer-preview/>
- 授業で使っている画面は、これまでどおり <https://tntetsu.github.io/JSVisualizer/> です（こちらは変えていません）
- 今の JS 版と動きが違う所があります。違いは学期後（2027 年 2 月以降）に 1 件ずつ選んでから、本番の画面にまとめます

## 何から作っているか

このリポジトリには画面のソースを置いていません。`.github/workflows/deploy.yml` が、次のタグを取ってビルドし、GitHub Pages に出します。

| もの | リポジトリ | タグ |
|---|---|---|
| 画面 | JSVisualizer の `feature/multilang` | `multilang-2026.12.07.2` |
| 新しい JS のエンジン | JSInterpreter の `feature/js-lezer` | `multilang-lezer-2026.12.07` |
| 画面が参照する今の JS 版 | JSInterpreter の `master` | `multilang-master-2026.11.25.2` |

出す版を変えるときは、`deploy.yml` の `env` のタグを書き換えて `main` に push します。
