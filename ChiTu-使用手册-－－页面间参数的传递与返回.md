## 页面间参数的传递
两个页面间参数的传递，一般情况下，我们可以通过 URL 来传递。但是，通过 URL 传递，只能传递值类型的数据。也就是说，你无法传递一个对象。

ChiTu 的 Application 提供了一个 redirect 方法，这个方法可以把一个对象的参数，传递到另外一个页面。

## 页面间参数的返回
我们一般可以通过事件来把值返回到上一个页面。


现在把 product/list 页面改一下。

```html
<div class="container">
    <h1>
        Product List Page
    </h1>
    <button name="btn_open_item" class="btn btn-default">
        打开产品页面
    </button>
</div>
```

```ts
import app = require('application');
import ProductItemPage = require('modules/home/product/item');

export = class ProductListPage extends chitu.Page {
    constructor(args) {
        super(args);
        $(this.element).find('[name="btn_open_item"]')
            .click((event) => this.on_click(event.srcElement));
    }

    on_click(sender) {
        app.redirect('#home/product/item', { name: 'Product List ' }).done((page: ProductItemPage) => {
            page.closed.add((sender, args) => {
                alert(args.name + ' 已关闭')
            });
        });
    }
}
```

另外，再创建 product/item 页面，内容如下

```html
<div class="container">
    <h1>
        Product Item Page
    </h1>
    <button name="btn_back" class="btn btn-default">
        返回
    </button>
</div>
```

```ts
import app = require('application');

class ProductItemPage extends chitu.Page {

    constructor(args: chitu.PageArguemnts) {
        super(args);


        alert(this.routeData.values.name);

        $(this.element).find('[name="btn_back"]').click(() => {
            app.back();
        });

        this.closed.add((sender, args) => {
            args.name = "Product Item";
        })
    }
};

export = ProductItemPage;
```

运行 product/list 页面，如下图

![](http://images.cnblogs.com/cnblogs_com/ansiboy/172000/o_QQ20160624-3.png)

点击按钮

![](http://images.cnblogs.com/cnblogs_com/ansiboy/172000/o_QQ20160624-4.png)
