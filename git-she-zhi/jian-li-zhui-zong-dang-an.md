# 建立追蹤檔案

### 加入檔案給git 控管 (到暫存區)

```
git add file
```



### 如果要加入全部檔案&#x20;

```
git add .
```

```
git add --all
```

{% hint style="info" %}
查詢目前狀態 指令 `git status`
{% endhint %}

{% hint style="warning" %}
`--all` 跟 `.` 參數有什麼不一樣？」，答案會跟所使用的 Git 版本不同以及執行指令時的目錄而有所差異。\
\
舊版本（1.x 版）的 \
git add .  不會加入刪除檔案，要打git add --all \
\
新版本 (2.x版)\
兩者都一樣，沒差了
{% endhint %}

