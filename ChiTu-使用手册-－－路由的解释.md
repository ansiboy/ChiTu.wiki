## parseUrl 函数
Application 对象，有一个名为 parseUrl 的属性，可以通对其赋值，改成默认的 URL 解释。我们来看一下其定义
```ts
class Application {
    parseUrl: (url: string) => RouteData;
}

interface RouteData {
    actionPath: string;
    viewPath: string;
    values: any;
    pageName: string;
    resource?: string[];
}
```
ChiTu框架在加数据时，先对 URL 对进行解释成 RouteData，然后根据 RouteData 的结果来进行加载。其中：actionPath 是指 JS 文件，viewPath 是 html 文件, resource 是其它资源文件，例如 css 样式文件。pageName 指的是页面的名称。

默认情况下：






