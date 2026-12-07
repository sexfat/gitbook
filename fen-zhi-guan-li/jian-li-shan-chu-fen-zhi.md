---
description: 分支的刪除跟建立
---

# 建立 / 刪除分支 /改名

## 分支的建立

#### 分支的查詢，如果是所在的分支，就會顯示一個 \*

```bash
$ git branch 
```

master\
dev\*



#### 分支的新建

```bash
git branch name
```

{% hint style="info" %}
如果要同時建立與轉換分支&#x20;

`可以用git checkout -b name`
{% endhint %}

## 分支的刪除

把name 這個分支刪除

```
git branch -d name
```

master \*\
name

{% hint style="warning" %}
&#x20;如果有未合併的分支，要用 -D 才會強制刪除
{% endhint %}

## 分支更名

把分支更改姓名

```bash
git branch -m <old_name> <new_name> 改名字 (如果有同名會失敗，改用 -M 可以強制覆蓋)
```

