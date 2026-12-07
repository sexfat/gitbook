---
description: 先把遠端紀錄載回來
---

# Git Fetch

## Fetch 指令

遠端數據庫的"內容" 不會合併，只會載入遠端 Commit 紀錄

```
$ git fetch
```

![執行git fetch](<.gitbook/assets/截圖 2021-07-26 上午8.49.17.png>)

![遠端commit 會先回來](<.gitbook/assets/截圖 2021-07-26 上午8.49.46.png>)

{% hint style="info" %}
&#x20;git pull = git fetch + merge\
好處：是你可以先看紀錄，再**選擇要不要合併**
{% endhint %}

## Git pull

遠端數據庫的內容會自動合併

