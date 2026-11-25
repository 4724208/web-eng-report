# 第9回 Webエンジニアリング演習　レポート
## 学籍番号
4724208 
## 1.  Stateの一覧と 役割

- `todos`:TODOの一覧を保持する
- `title`:入力中の文字列を保持する

## 完了ボタンから画面更新まで

ボタンを押すと、`App` の `toggleTodo` がPropsで渡された `onToggle` として呼ばれる。`toggleTodo` が `setTodos` で完了を切り替え、Stateが変わるので画面も更新される。Stateの持ち主は `App` で、子は関数を呼ぶだけ。

## 空白入力を防ぐコードと確認結果

```tsx
const trimmed = title.trim();
if (trimmed === "") return;
```



空文字・・・追加されない
空白のみ・・・追加されない
前後に空白がある文字・・・追加される
通常の入力・・・追加される
