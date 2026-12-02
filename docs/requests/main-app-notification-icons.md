# 本体への依頼：アプリ内通知のアイコンを足し、未読の赤い帯をなくす

> 送り先：イベクリ本体を開発している Claude Code
> 作成：2026-11-30（紹介サイト側。本体の main（`1e6e6a4`）の `public/js/views/mainBoard.js` の `_notifRowHtml`・`_NOTIF_ICONS`・`_notifIcon`、`public/css/object/project/_notification.css`、`server.js` の通知を作るところを読んで確かめた）
> Usami の依頼（2026-11-30。§2 のチャットの通知は 2026-12-02 に足した）

---

## 1. 参加申請の通知のアイコンを icon-mini-join にする

### いま

- 「〇〇 さんが『△△』への参加を申請しました」は `type: 'member_applied'`（`server.js` の参加申請の受付。管理者に届く）
- `_NOTIF_ICONS` に `member_applied` が無いので、`_notifIcon()` の `default`（灰色の丸の SVG）が出ている
- 申請した人はまだ `members` ではなく `pendingMembers` にいるので、`_notifRowHtml` の `actor` が見つからず、アバターではなくこのアイコンが出る

### 直すこと

`_NOTIF_ICONS` に1行足す（`member_joined` と同じ素材・同じ青の背景）：

```js
  member_applied:     { file: 'icon-mini-join.svg',              bg: _NOTIF_BG_BLUE },
```

## 2. タスクのチャットの通知：送った人が抜けたあとは icon-mini-comment

### いま

- 「〇〇 さんが『タスク名』にコメントしました：…」は `type: 'chat_message'`（`server.js` のタスクのチャットの送信）
- ふだんは送った人がメンバーにいるので、`_notifRowHtml` でアバターが出る（**これはこのまま**）
- 送った人がイベントを抜けたあとは `actor` が見つからず、`_NOTIF_ICONS` にも無いので、灰色の丸（`default`）が出ている

### 直すこと

`_NOTIF_ICONS` に1行足す。背景は、同じ素材を使う `public_comment` と同じ黄色（素材の線の色が #F9B900 のため）：

```js
  chat_message:       { file: 'icon-mini-comment.svg',           bg: _NOTIF_BG_YELLOW },
```

- `_notifRowHtml` は変えない。アバターが出るかどうかは今の判定（`actor` がメンバーに見つかるか）のまま。見つからないときだけ、このアイコンが出る
- ★`archive_published` のように「いつも種類のアイコン」にはしない

## 3. 未読の赤い帯をなくす

### いま

`public/css/object/project/_notification.css`：

```css
/* 未読は左に赤い帯を出し、本文も太字にする（色だけの情報にしない）*/
.p-notification__swipe-card.is-unread {
  border-left: 4px solid var(--color-danger);
  background-color: var(--color-bg);
}
```

### 直すこと

- `border-left: 4px solid var(--color-danger);` を消す。コメントも「未読は本文を太字にする」などに直す
- 未読の本文の太字（`.p-notification__swipe-card.is-unread .p-notification__message`）と背景色はそのまま残す（未読と既読の見分けは太字で付く）
- 帯の 4px が無くなるので、未読の行の中身が左へ 4px 動く。既読の行と並びがそろうか見る

## 4. 調べた結果：アイコンの決まっていない通知

本体が作る通知の種類（`server.js` の `type:`）と `_NOTIF_ICONS` を突き合わせた。

| 種類 | 文面 | アイコン |
|---|---|---|
| `member_applied` | 〇〇 さんが「…」への参加を申請しました | **無い**（§1 で足す） |
| `chat_message` | 〇〇 さんが「タスク名」にコメントしました：… | **無い**（§2 で足す。抜けた人のときだけ出る） |
| `motivation_reaction` | 意気込みへのリアクション | 🔥（`icon-fire.svg`。`_notifIcon` の switch） |
| ほかの12種類 | 完了・自分が担当に・応募（2種類）・担当が決まった・参加・役割・作成・変更・未完了に戻す・みんなの記録のコメント・アーカイブの公開 | 決まっている |

- アイコンが出るのは「やった人がメンバーに見つからない」ときだけ（見つかればアバター）。種類のアイコンが要るのは主に、システムからの通知・申請中の人・抜けた人の通知

## 5. 確かめること

1. 別のアカウントで招待リンクから参加を申請し、管理者の通知タブで、その通知に青い丸の `icon-mini-join` が出ること
2. タスクのチャットに書き込んだ人の通知は、ふだんはその人のアバター。その人がイベントを抜けたあとに通知タブを開き直すと、黄色の丸の `icon-mini-comment` に変わること
3. 未読の通知に左の赤い帯が無く、本文が太字であること。既読にすると太字が戻ること
4. 未読と既読の行で、アイコンと文字の左の位置がそろっていること
