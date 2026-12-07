# Git fetch 下載遠端資料不合併

執行 pull，遠端數據庫的內容會自動合併。但是，有時候只是想確認遠端數據庫的內容卻不是真的想合併，在這種情況下，請使用 fetch。

```
git fetch
```

{% hint style="info" %}
實際上，pull的內容就是fetch + merge的內容所組成的。
{% endhint %}
