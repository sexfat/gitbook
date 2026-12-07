---
description: 合併分支並修改分支紀錄
---

# Git rebase

## merge 合併

git  merge Ａ分支   通常會產生一個commit ID &#x20;

```
$ git merge A
```

![](<.gitbook/assets/截圖 2021-07-26 上午8.30.57.png>)

{% hint style="info" %}
merge 完 會新增加一個節點 Merge branch 'third' into dev
{% endhint %}

![](<.gitbook/assets/截圖 2021-07-26 上午8.25.43.png>)

## rebase 合併

git rebase A 分支   會複製分支到現有分支上

```bash
$ git rebase A
```

![sourcetree rebase ](<.gitbook/assets/截圖 2021-07-26 上午8.30.31.png>)



{% hint style="info" %}
現有分支dev 對third  使用rebase合併
{% endhint %}

![會複製原來的分支上](<.gitbook/assets/截圖 2021-07-26 上午8.25.29.png>)

{% hint style="danger" %}
~~**不要對已經推出去**~~的分支去做 rebase ，以免造成別人的困擾

_使用時機：整理自己的分支使用_
{% endhint %}









