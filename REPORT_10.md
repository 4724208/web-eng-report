# 第10回 Webエンジニアリング演習レポート
## 学籍番号
4724208
## URLとファイルの対応
URLは app フォルダの中のフォルダ名で決まる。page.tsx があるフォルダがページになる。

- / → app/page.tsx
- /about → app/about/page.tsx
- /todos → app/todos/page.tsx

page.tsx を置かずにフォルダだけ作ると、404 になった。

## layoutとchildrenの役割
layout.tsx は全ページ共通の外枠(ナビゲーション)を書くファイル。
children には、URLに合った page.tsx の中身が入る。
'''
import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        <main>{children}</main>
      </body>
    </html>
  );
}
'''
## 3ページの動作確認
Home、About、TODO を行き来して、ナビゲーションは同じで中身だけ変わることを確認した。
'''
import Link from "next/link";

export default function HomePage() {
  return (
    <section>
      <h1>Web Engineering TODO</h1>
      <p>Next.jsでTODOアプリを少しずつ作る。</p>
      <p>
        <Link href="/todos">TODOページへ</Link>
      </p>
    </section>
  );
}
'''
'''
export default function AboutPage() {
    return (
      <section>
        <h1>このアプリについて</h1>
        <p>TypeScriptとNext.jsの基本を学ぶためのTODOアプリである。</p>
      </section>
    );
}
'''
'''
export default function TodosPage() {
    return (
      <section>
        <h1>TODO</h1>
        <p>ここに今後、TODOの一覧を作成する。</p>
      </section>
    );
}
'''






