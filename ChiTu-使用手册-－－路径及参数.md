## 页面的加载
在浏览器输入 url，例如：http://localhost:8080/chitu/scaffold/#home/index?text=欢迎使用 ChiTu

ChiTu 会将 url 中的 hash 即：#home/index?text=欢迎使用 ChiTu，默认情况下，会转换成路径 modules/home/index 然后加载相应的 html 和 js 文件。即：modules/home/index.html 和 modules/home/index.js 文件。

所以，在默认情况下，所有的页面都应该放在 moudles 目录。
 
（注：以上提及的，都是在默认情况，事实上，这些都是可以配置或重写的，后面会提到）

## 页面的参数
默认的情况，在 url 的 hash 的最后，形如 ?name1=value11&name2=value2 的字符串来传递参数。 

## 参数的获取
获取参数值，有两种办法

1. 通过 page 类中的 routeData 属性来获取，例如：page.routeData.values.name1，其中 name1 为参数名称。
2. 通过事件的 args 参数获取
```js
page.load.add((sender, args) => {
      let value1 = args.name1;
})
```

