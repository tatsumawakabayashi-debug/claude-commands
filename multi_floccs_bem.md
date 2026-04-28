# FLOCSS BEM カスタムマークアップスキル

セクションのデザインカンプ（キャプチャ画像）とブロック名を受け取り、FLOCSS BEMのルールに従ってHTMLをマークアップし、SCSSファイルを生成する。

---

## ワークフロー

1. 画像を読み取りセクションの構造を把握する
2. 指定されたブロック名でBEMクラスを設計する
3. HTMLを生成する（L・Uクラスを適切に付与）
4. SCSSファイルを生成する
5. `src/style.scss` に `@use` を追加する

---

## BEM ルール

- **ブロック名**はユーザーが指定する
- **P層のブロックには必ず `p-` プレフィックスをつける**（例：`about` → `.p-about`）
- エレメント名・モディファイアはデザインを読んでClaudeが判断する
- セパレータは `__`（エレメント）と `--`（モディファイア）を使用する

---

## Lクラス（レイアウト）

FLOCSSのL層。SCSSファイルは既存のものを使用するため生成しない。

| 要素 | クラス |
|------|--------|
| `section`（通常ページ） | `l-sec` |
| `section`（サブページ） | `l-subpage-sec` |
| `header` | `l-header` |
| `footer` | `l-footer` |

通常ページかサブページかはユーザーの指示・文脈から判断する。不明な場合は確認する。

---

## Uクラス（ユーティリティ）

FLOCSSのU層。SCSSファイルは既存のものを使用するため生成しない。

| タグ | クラス |
|------|--------|
| `p` | `u-text` |
| `h2` | `u-heading-lg` |
| `h3` | `u-heading-mid` |
| `h4` | `u-heading-sm` |
| `h5` | `u-heading-xs` |

- `h1` はデザイン依存度が高いためUクラスを付与しない
- デザイン上で明らかに見出しの役割を持つ要素に適切なUクラスを当てる

---

## Cコンポーネント（ライブラリ）

既存のカプセル化済みコンポーネントは `{{ComponentName}}` の記法でHTMLに差し込む。
SCSSファイルの生成・編集は行わない。

---

## Pファイル生成ルール

ブロック名を受け取ったら以下を実行する。

### SCSSファイルの生成

パス：`src/scss/project/_[blockname].scss`

```scss
@charset "utf-8";
@use "../foundation/all" as global;
```

### style.scss への追記

`src/style.scss` に以下を追加する（アンダースコアなし）：

```scss
@use "./scss/project/[blockname]";
```

---

## 画像ルール

`img` タグには以下を必ず付与する：

```html
<img src="/src/assets/img/dummy.webp" alt="[内容に応じた仮テキスト]" loading="lazy">
```

---

## 触らないもの

- F層のSCSSファイル（プロジェクト全体設定）
- L層のSCSSファイル（既存）
- U層のSCSSファイル（既存）

---

## 使用例

```
[セクションのキャプチャ画像]
これを about セクションとしてマークアップして
```

↓ Claudeが生成するもの

- HTML（`p-` プレフィックス付きBEMクラス + L/Uクラス付き、imgは `loading="lazy"` / `src="/src/assets/img/dummy.webp"` / 仮altを付与）
- `src/scss/project/_about.scss`
- `src/style.scss` への `@use "./scss/project/about";` 追記
