# Wontfix
## Markdownの仕様
### URL内の`__`が壊れる (`**`等も同様)
https://talk.commonmark.org/t/markup-collision-with-underscores-in-link-texts/1016  
[markdown-it/markdown-it#588](https://github.com/markdown-it/markdown-it/issues/588)  
[markdown-it/markdown-it#580](https://github.com/markdown-it/markdown-it/pull/580)  

### `**`/`==`/`!!`内に`(`を含む特定の場合に太字/marker/spoilerにならない
```
a**(a**  **内に`(`、任意の文字(一文字以上)の順に文字があり、**の前に任意の文字(一文字以上)がある場合
**b)**b  **内に任意の文字(一文字以上)、`)`の順に文字があり、**の後に任意の文字(一文字以上)がある場合
c**(c)**c 上記のいずれかに該当する
```

[CommonMarkのデモ](https://spec.commonmark.org/dingus/?text=a\**\(\**%0A%0Aa\**\(a\**%0A%0A\**\(\**%0A%0A\**\(a\**%0A)  
[commonmark/commonmark-spec#488](https://github.com/commonmark/commonmark-spec/issues/488)  
[commonmark/commonmark-spec#650](https://github.com/commonmark/commonmark-spec/issues/650)  

### 罫線付き見出し
```
aa
---
aa
```

水平線にしたい場合は改行を入れる必要がある  
[CommonMarkの仕様とか - Qiita](https://qiita.com/Prof-Cheese/items/9629438b06aacc068c98#5-%E7%BD%AB%E7%B7%9A%E4%BB%98%E3%81%8D%E8%A6%8B%E5%87%BA%E3%81%97)

### リスト
```
- aa
- bb
cc
```
これはccがbbと同じ階層になる  
[CommonMark仕様 0.29 例260](https://spec.commonmark.org/0.29/#example-260)

## Markdown関連の仕様
### 特定の場合にメンションにならない
`:stamp:@aa`のようにスタンプの直後にメンション記法が来た場合にならない [#1854](https://github.com/traPtitech/traQ_S-UI/issues/1854)

## その他
- メッセージにスタンプを押したときのアニメーションがチャンネル表示時にも起こる
- アクティビティで「同じチャンネルでは一つしかメッセージを表示しない」にしているとき、各チャンネルの最新のメッセージが削除されるとそのチャンネルがアクティビティから消える
- macからの投稿をWindowsから見ると文字化け(``: `BS`)が入ることがあるようです
  - mac側の仕様 https://blog.right-apps.com/develop/2018/post-62/
