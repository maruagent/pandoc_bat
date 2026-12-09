# pandoc_bat

## 概要

`pandoc_bat` は、複数の Word 文書（`.docx`）を Markdown（`.md`）へ一括変換するための小さなツールである。変換には pandoc を使い、`pandoc_bat.bat` にファイルをドラッグ＆ドロップするだけで実行できる。

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `pandoc_bat.bat` | 変換を実行するバッチファイル |

## 前提条件

- pandoc がインストールされていること。
- 公式サイトは <https://pandoc.org/installing.html> である。
- バッチ内のコメントでは `pandoc-3.7.0.2-windows-x86_64.msi` を導入例として挙げている。

## 使い方

1. 変換したい `.docx` ファイルを用意する。
2. `pandoc_bat.bat` に `.docx` ファイルをドラッグ＆ドロップする。
3. 元の `.docx` と同じフォルダに、同じ名前の `.md` ファイルが生成される。
4. 処理の最後は `pause` で停止するため、結果を確認してから任意のキーを押して閉じる。

複数の `.docx` をまとめてドロップすると、それぞれを順に変換する。

## 変換仕様

バッチの中心は次の処理である。

```bat
for %%f in (%*) do (
    pandoc "%%f" -f docx -t gfm --wrap=preserve -o "%%~dpnf.md"
)
```

| 指定 | 意味 |
| --- | --- |
| `%*` | バッチに渡されたすべてのファイル（ドラッグ＆ドロップされた `.docx`） |
| `-f docx` | 入力形式を Word 文書（`.docx`）として扱う |
| `-t gfm` | 出力形式を GitHub Flavored Markdown（GFM）にする |
| `--wrap=preserve` | 元の改行位置をなるべく保持する |
| `-o "%%~dpnf.md"` | 入力ファイルと同じフォルダ・同じ名前で、拡張子だけ `.md` にしたファイルへ出力する |

`%%~dpnf` は、ドライブ・フォルダ・ファイル名（拡張子なし）を展開する。

## 注意点

- 文字コードは ANSI（American National Standards Institute、Shift_JIS）で保存する。UTF-8 で保存すると、余計な空白やバックスラッシュが入り、動作しない可能性がある。
- 出力先に同名の `.md` がある場合は上書きされる。必要に応じて事前に退避する。
- pandoc が `PATH` に通っていないと変換に失敗する。

## リポジトリ

<https://github.com/maruagent/pandoc_bat>
