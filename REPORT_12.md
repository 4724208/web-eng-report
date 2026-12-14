# 第12回 Webエンジニアリング
## 学籍番号
4724208

## Promise と await の役割
Promiseは、あとで完了する処理の結果を表す。awaitは、その完了を待ってから次の処理へ進む。

```ts
export async function getTodos(): Promise<Todo[]> {
  await new Promise<void>((resolve) => setTimeout(resolve, 1500));
  return todos;
}
```

1.5秒の待機の後に、TODOが2件表示された。

## 4状態と表示ファイルの対応
 状態       ファイル         対応 
待機の時　   loading.tsx    ページを再読み込みする
1件以上の時　page.tsx　      return todos
0件　       page.tsx        return[]
失敗　      error.tsx       throw new error


## 0件表示の実装と確認
配列の長さが0かどうかを三項演算子で判定し、表示を切り替えた。見出しと入力欄は分岐の外に置いた。

```tsx
{todos.length === 0 ? (
  <p>登録されているTODOはない。</p>
) : (
  <TodoList todos={todos} />
)}
```
0件・・・「登録されているTODOはない。」
2件・・・一覧が表示された。
