
```kotlin
scopeNetLife {

  val data = get<String>(
    "https://raw.githubusercontent.com/liangjingkanji/BRV/master/README.md",
    absolutePath = true
  )

  textView.text = data.await()
}
```

`Model` 泛型如果换成String, 将会在成功回调中得到字符串对象.

