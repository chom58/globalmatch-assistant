# GlobalMatch Assistant

外国人エンジニアと日本企業をつなぐ人材紹介業務のための、小さな自動化ツール群。

当初は Streamlit の Web アプリ（`app.py`）として作ったが、いまは使っていない。日々の業務で動いているのは、下の表にあるバッチとスクリプトである。

## いま使っているもの

| ツール | 場所 | 何をするか | 動かし方 |
|---|---|---|---|
| CV×JD マッチング | `jev_poc/` | 候補者1人の CV を求人ライブラリ全件と突き合わせ、9次元で採点して上位を根拠つきで並べる | 手元で `python jev_poc/match.py --cv "CV.pdf"` |
| Slack CV ウォッチ | `slack_cv_watch/` | Slack チャンネルに届いた CV を共有ドライブへ自動保存する | Google Apps Script（1時間おき） |
| ATS 求人ウォッチ | `ats_watch/` | 求人のオープン／クローズを検知し、社内の求人管理への反映漏れを毎朝 Slack に通知する | Google Apps Script（毎朝） |

Apps Script の2本は、`.gs` ファイルの中身を Apps Script のエディタへ貼り付けて動かす。リポジトリを更新しただけでは反映されない。設定手順は各フォルダの README にある。

### CV×JD マッチング（`jev_poc/`）

2段構えで採点する。第1段は Jev（TypeSafe）で全求人を採点し、日本語要件で足切りしてから並べる。第2段は上位の数件だけを Claude Code（`claude -p`）で根拠つきに採点し直す。

```bash
pip install -r requirements.txt
export TYPESAFE_API_KEY="your-api-key"

python jev_poc/match.py --cv "CV.pdf"              # 第1段＋第2段（上位5件）
python jev_poc/match.py --cv "CV.pdf" --refine 0   # 第1段のみ
```

CV は外部から届く文書なので、読み込むときに隠し指示と不可視文字を調べる（`cv_guard.py`）。求人の読み込み元は `jev_poc/sources.example.json` を `sources.local.json` にコピーして設定する。

## このリポジトリに入れていないもの

公開リポジトリなので、個人情報と取引先の情報を含むものは `.gitignore` で除外している。

- CV・JD の本文、採点結果、キャッシュ（`jev_poc/data/`・`results/`・`cache/`）
- CV を匿名化するバッチと、その入出力（`匿名化/`）
- 求人打診文や LinkedIn 投稿を作る Web ツール（`intent-recruiting/`。別のリポジトリとして管理している）

## 使っていないコード

Streamlit アプリに関わる次のファイルは、参照用に残している。新しい機能はここに足さない。

- `app.py`、`translations.py`、`slides_export.py`、`rirekisho_export.py`、`templates/rirekisho_a4.xlsx`
- `test_pii_removal.py`、`.devcontainer/`

`prompts.py` だけは別で、`jev_poc/` からも読み込んでいる。

## テスト

```bash
python -m unittest discover -s jev_poc -p "test_*.py"   # CV×JD マッチング
cd ats_watch && node test/test_parse.mjs                 # ATS 求人ウォッチのメール解析
```

## ライセンス

Private - All rights reserved

`jev_poc/posting_guard.py` と `jev_poc/page_decode.py` は MIT ライセンスのコードを取り込んだもの（`jev_poc/LICENSE.posting_guard`）。
