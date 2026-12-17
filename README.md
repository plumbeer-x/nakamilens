# <img src="icon.svg" width="32" alt="NakamiLens icon"> NakamiLens

**言語切替は、画面右上の「⚙ 設定」の一番上にあります。**
**The language toggle is at the very top of Settings (⚙ button, top right).**

---

## 日本語

NakamiLens v1.0.0 ・ by plumbeer-x ・ [最新版を確認（GitHub）](https://github.com/plumbeer-x/nakamilens)

NakamiLens は、AIモデルファイルと生成画像の「中身」（埋め込みメタデータ）を、ブラウザの中だけで確認できる単一HTMLツールです。インストール不要、外部ライブラリ不使用です。

### 使い方

- **ブラウザでそのまま使う**：[https://plumbeer-x.github.io/nakamilens/](https://plumbeer-x.github.io/nakamilens/) を開いて、ファイルをドロップするだけです。
- **ダウンロードして使う**：このリポジトリの `NakamiLens.html` をダウンロードして（ファイル名をクリック → 右上のダウンロードアイコン）、ブラウザで開いてください。オフラインでも照合以外の機能はすべて使えます。

### できること

- **モデル解析**：`.safetensors` はヘッダーだけを読むので、数GBあっても一瞬で開けます。種類（LoRA／チェックポイント／VAE／ControlNet等）の推定、ベースモデル、LoRAランク、トリガーワード候補、学習情報、dtype構成、パラメータ数を表示します。`.gguf`、`.ckpt`／`.pt`／`.pth`（ZIPコンテナの目録のみ。pickleは実行しません）にも対応します。
- **画像解析**：PNG／JPEG／WebP／GIF／AVIF／TIFF の生成情報を表示します。Forge・AUTOMATIC1111形式のプロンプト／ネガティブ／Seed／サンプラー／使用モデル・LoRA・Embedding（TI hashes）とハッシュ、ComfyUIのワークフロー、NovelAI形式にも対応します。
- **オンライン照合**：ドロップすると自動で Civitai（`nsfw=true`、ログイン不要）と Hugging Face に照合し、モデル名・作者・トリガーワード等をツール内に表示します。配布ページへのリンクは civitai.red です（開く時にログインが必要な場合があります）。名前検索の結果は「候補（未確定）」として表示され、ハッシュが一致した時だけ「ハッシュ特定済み」になります。ハッシュ計算中はその旨と進捗が照合カードに表示されます。
- **ハッシュ計算**：モデルのSHA-256をサイズ問わず自動計算します。Web Workerで1件ずつ順番に裏で回るので画面は固まりません（Workerが使えない環境では自動で通常方式に切り替わります）。進捗・キャンセル・全停止付き。結果はキャッシュされ、同じファイルを再度ドロップした時は再計算を省略します。
- **コピー・書き出し**：プロンプト単体、Forgeに貼り戻せる全設定、トリガーワード、Markdown要約のコピー。単体／一覧の txt・JSON・CSV・Markdown 書き出し。
- **メタデータ削除**：画像の生成情報だけ／全部（色プロファイルは保持）を選んで、消したコピーを保存できます。元ファイルは変更しません。全画像一括ZIP保存もできます。
- 画像50件・モデル20件まで同時読み込み。一覧内検索（ファイル名・特定名）と絞り込み付き。検索欄にキーワードを入れると「Civitaiで検索」ボタン（Enterでも可）でCivitaiのキーワード検索もできます。日英切替、ライト／ダーク（OS連動の自動あり）。

### プライバシー

ファイルの解析はすべてブラウザ内で行われ、ファイル自体やプロンプトが送信されることはありません。オンライン照合で外部（Civitai／Hugging Face）に送るのは、**SHA-256ハッシュとファイル名（モデル名）だけ**です。初回起動時に説明が表示され、設定で自動検索をOFFにすることもできます。オフラインでも照合以外の機能はすべて使えます。

### 注意

表示される情報には、埋め込みメタデータや外部サービスに基づく推定が含まれます。名前検索の候補やトリガーワード等が必ずしも正しいとは限りません。ハッシュ一致は同一ファイルである強い根拠になりますが、配布元の情報自体が誤っている場合もあります。

### 利用条件

LICENSE ファイルをご覧ください（自分の利用範囲での使用・カスタマイズ自由、改変後も含め再配布禁止）。

---

## English

NakamiLens v1.0.0 ・ by plumbeer-x ・ [Check for updates (GitHub)](https://github.com/plumbeer-x/nakamilens)

NakamiLens is a single-file HTML tool that inspects the embedded metadata inside AI model files and generated images, entirely in your browser. No installation, no external libraries.

### How to use

- **Use it in your browser**: open [https://plumbeer-x.github.io/nakamilens/](https://plumbeer-x.github.io/nakamilens/) and drop files in.
- **Download it**: download `NakamiLens.html` from this repository (click the filename, then the download icon at the top right) and open it in your browser. Everything except online lookup works offline.

### Features

- **Model inspection**: `.safetensors` files are read header-only, so multi-GB files open instantly. Shows inferred type (LoRA / checkpoint / VAE / ControlNet, etc.), base model, LoRA rank, trigger-word candidates, training info, dtype mix, and parameter count. Also supports `.gguf` and `.ckpt` / `.pt` / `.pth` (ZIP container listing only; pickle is never executed).
- **Image inspection**: generation info from PNG / JPEG / WebP / GIF / AVIF / TIFF — Forge/AUTOMATIC1111 prompt, negative, seed, sampler, model/LoRA/Embedding (TI hashes) names and hashes, ComfyUI workflows, and NovelAI format.
- **Online lookup**: on drop, files are automatically identified via the Civitai API (`nsfw=true`, no login needed) and Hugging Face, shown in-tool with model name, creator, and trigger words. Links go to civitai.red (opening them may require login). Name-search results are shown as unconfirmed candidates; only a hash match is marked "Identified by hash". While hashing is in progress, the lookup card shows its status and progress.
- **Hashing**: SHA-256 is computed automatically for models of any size, sequentially in a Web Worker in the background (with automatic fallback if Workers are unavailable), with progress, per-file cancel, and stop-all. Results are cached so re-dropping the same file skips recomputation.
- **Copy & export**: copy prompt, full Forge-pasteable parameters, trigger words, or a Markdown summary. Export single items or the whole list as txt / JSON / CSV / Markdown.
- **Metadata removal**: save a cleaned copy of an image with generation info only, or all metadata removed (color profile kept). Originals are never modified. Bulk-clean all images into a ZIP.
- Up to 50 images and 20 models at once, with in-list search (filename / identified name) and filters. Typing a keyword also offers a "Search Civitai" button (or press Enter) for a Civitai keyword search. Japanese/English UI, light/dark themes with OS-following auto mode.

### Privacy

All parsing happens locally; files and prompts are never uploaded. Online lookup sends **only SHA-256 hashes and file/model names** to Civitai / Hugging Face. A notice explains this on first launch, and auto lookup can be turned off in Settings. Everything except lookup works offline.

### Disclaimer

Displayed information includes estimates based on embedded metadata and external services. Name-search candidates and trigger words may be wrong. A hash match is strong evidence of the same file, but information on the source site may itself be incorrect.

### License

See the LICENSE file (free to use and customize for your own use; redistribution prohibited, including modified versions).

---

## 更新履歴 / Changelog

- **v1.0.0**（2026-12-16）：初版。モデル／画像メタデータ解析、Civitai・Hugging Face照合（Embedding含む）、SHA-256計算、コピー・書き出し、メタデータ削除、日英切替。
