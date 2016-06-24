本示例演示如果创建一个页面。在该例子里，演示创 产品列表页 及 产品页面

用 VSCode 或其它开发工具，打开 chitu-demo 目录

![](http://images.cnblogs.com/cnblogs_com/ansiboy/172000/o_QQ20160624-0.png)

## 创建列表页
在 modules/home 文件夹，创建 list.html 和 list.ts 文件

![](http://images.cnblogs.com/cnblogs_com/ansiboy/172000/o_QQ20160624-1.png)

list.html 内容如下
```html
<div class="container">
    <h1>
        Product List Page
    </h1>
</div>
```

list.ts 内容如下
```ts
export = class ProductListPage extends chitu.Page {

}
```

在浏览器输入：http://localhost:8080/chitu/demo/#home/product/list 即可看到：

![](http://images.cnblogs.com/cnblogs_com/ansiboy/172000/o_QQ20160624-2.png)



