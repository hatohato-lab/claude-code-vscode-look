# claude-code-vscode-look

VS Code の中で Claude Code を複数の枠に並べて使うときの、見た目の設定です。
枠の境界とタブに色を付け、別の枠に間違って入力することを減らします。

新しいパソコンでも、命令文を1つ貼り付ければ、同じ見た目に戻せます。

## 設定で変わること

VS Code のユーザー設定（[vscode-settings.json](./vscode-settings.json)）

| 設定 | 値 | 変わること |
|---|---|---|
| `editorGroup.border` | `#000000` | 枠と枠の境界線が黒になる |
| `tab.activeBackground` | `#0066FF` | いま操作している枠の、開いているタブの背景が濃い青になる |
| `tab.activeForeground` | `#FFFFFF` | 同じタブの文字が白になる |
| `tab.unfocusedActiveBackground` | `#CCE0FF` | ほかの枠の、開いているタブの背景が薄い青になる |
| `tab.unfocusedActiveForeground` | `#000000` | 同じタブの文字が黒になる |

Claude Code のユーザー設定（[claude-settings.json](./claude-settings.json)）

| 設定 | 値 | 変わること |
|---|---|---|
| `promptSuggestionEnabled` | `false` | 空の入力欄に、入力候補の文が出なくなる |

## 使い方

### Claude Code に任せる方法

1. [setup-prompt.md](./setup-prompt.md) を開き、箱の中をすべてコピーする
2. 新しい環境の Claude Code に貼り付ける
3. 報告を読み、複製の場所と確認の結果を見る

命令文には、変更の前に複製を残すことと、ほかの設定を消さないことを入れてあります。

### 手で追加する方法

1. 次の2つのファイルの複製を残す
2. 2つの JSON の項目を、それぞれのファイルに追加する

| 設定 | Windows での場所 |
|---|---|
| VS Code | `%APPDATA%\Code\User\settings.json` |
| Claude Code | `~/.claude/settings.json` |

`workbench.colorCustomizations` が既にあるときは、その中に追加してください。

### 反映される時期

- VS Code の色は、ファイルを保存した時点で反映される
- 入力候補の停止は、次に開くセッションから反映される

## 注意

- タブの色は、Claude Code のタブだけでなく、すべてのファイルのタブに付く
- 色は、明るい配色（Light 2026）で決めた。暗い配色では黒い境界線が見えにくいため、`editorGroup.border` を明るい色に変える
- サイドバーと下のパネルの境界線は、この設定では変わらない
- 環境変数 `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` が `true` のときは、入力候補の設定より優先される

## 設定ではできなかったこと

VS Code 1.151.1 と、Claude Code の拡張機能 2.1.353 で調べた結果です。

| 目的 | できない原因 |
|---|---|
| 開いているタブの文字を太字にする | VS Code に、タブの文字の太さを変える設定が無い。代わりにタブの色で目立たせた |
| 入力中の入力欄の外枠を、オレンジから青にする | 通常のモードの色が、拡張機能の中に固定の値で書かれている。VS Code の色の設定を参照していない |
| 入力していない入力欄の外枠だけを青にする | 新しい見た目（`claudeCode.newLook`）では、文字の色を薄めて作っている。変えると、ほかの文字の色も変わる |
| 境界線を太くする | `editorGroup.border` は色だけの設定で、太さを変えられない |

拡張機能のファイルを直接書き換える方法は、更新のたびに元へ戻るため、採用していません。

## 元に戻す方法

追加した項目を設定ファイルから削除するか、変更の前に残した複製の内容に戻します。

## ライセンス

[MIT](./LICENSE)

Anthropic と Microsoft の公式のものではありません。
