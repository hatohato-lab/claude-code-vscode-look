# Claude Code に貼り付ける命令文

次の箱の中をすべてコピーし、新しい環境の Claude Code に貼り付けてください。

````text
VS Code と Claude Code の設定ファイルに、次の項目を追加してください。

対象のファイルは2つです。

1. VS Code のユーザー設定
   Windows: %APPDATA%\Code\User\settings.json
   macOS: ~/Library/Application Support/Code/User/settings.json
   Linux: ~/.config/Code/User/settings.json
2. Claude Code のユーザー設定
   ~/.claude/settings.json（Windows では %USERPROFILE%\.claude\settings.json）

手順です。

1. 2つのファイルを読み、追加する項目と同じ名前の項目があるかを調べてください。
   違う値の項目があるときは、書き換える前に、今の値と新しい値を私に示して確認してください。
2. 変更の前に、それぞれのファイルの複製を同じフォルダーに残してください。
   複製の名前は settings.backup-日付-時刻.json の形にし、既にあるファイルを上書きしないでください。
3. 次の項目だけを追加してください。
   ほかの設定とコメントは、消さず、書き換えず、並べ替えないでください。
   「workbench.colorCustomizations」が既にあるときは、その中に追加してください。
   ファイルが無いときは、次の項目だけを入れて新しく作ってください。
4. 変更のあとにファイルを読み直し、次の2点を確認してください。
   正しい形式で読めること。追加した項目のほかは、複製と同じであること。
5. 変更したファイル、複製の場所、確認の結果を報告してください。

VS Code のユーザー設定に追加する項目です。

```json
{
  "workbench.colorCustomizations": {
    "editorGroup.border": "#000000",
    "tab.activeBackground": "#0066FF",
    "tab.activeForeground": "#FFFFFF",
    "tab.unfocusedActiveBackground": "#CCE0FF",
    "tab.unfocusedActiveForeground": "#000000"
  }
}
```

Claude Code のユーザー設定に追加する項目です。

```json
{
  "promptSuggestionEnabled": false
}
```
````
