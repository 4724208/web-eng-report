# 第13回 Webエンジニアリング演習レポート
## 学籍番号
 4724208
## GETの一覧表示と 入力欄の 無効化
`route.ts` にGETを作成し、`page.tsx` の `useEffect` から `/api/todos` を取得して一覧を表示した。
`/api/todos` でTODO 2件のJSONが返り、状態コードは200だった。画面にも同じ2件が表示された。入力欄は `disabled` で無効にした。
## POSTによる追加の実装
（変更したファイル・コード・要求と応答）
- `server/todos.ts`：配列へ追加する `createTodo`
- `app/api/todos/route.ts`：201で返す `POST`
- `app/todos/page.tsx`：`addTodo`
- `AddTodoForm.tsx`：入力の有効化と `onAdd` による送信

```ts
await onAdd(title);
setTitle("");
```

`POST /api/todos` に `{ title }` を送ると、201と作成した1件（`id`、`title`、`completed: false`）が返る。Networkで201を確認した。

サーバの `todos.push` は保存用の配列への追加で、`setTodos` はブラウザの表示用Stateの更新である。
サーバに追加してもStateは自動で変わらないため、応答を `setTodos` で加える。
## pageのState・ Effect・ 関数Props
（説明・コード・確認結果）
`todos` は一覧、`loading` は取得中かどうか、`error` は失敗時の案内を持つ。
`useEffect` は依存配列を `[]` にして、表示時に一覧を取得する。`addTodo` は関数Propsとしてフォームへ渡す。

```tsx
<AddTodoForm onAdd={addTodo} />
```

追加すると一覧が更新された。
## ボタン・Enter・再読み 込みの
（説明・コード・確認結果）
`form` の `onSubmit` で処理するため、ボタンとEnterの両方で送信できる。`preventDefault()` で画面遷移を止める。

ボタンでは一覧に追加され、入力欄が空になった。
Enter：（確認結果）
再読み込み：（確認結果）
