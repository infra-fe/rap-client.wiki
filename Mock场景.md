## Background

在前端开发阶段，对于同一接口，开发人员希望根据更改请求参数返回不同的响应内容，而不是频繁地更改配置或者创建不同的接口；

## Manual

* 点击界面上的场景设置按钮，在弹窗中进行新建或者编辑相应的场景；
![Scene Entrance](https://user-images.githubusercontent.com/27669637/146483825-d73b0e16-1144-4e2c-9cd2-cbe6aa10b275.png)

![Scene Config Modal](https://user-images.githubusercontent.com/27669637/146483996-850bece7-5110-4382-b78a-7c809ac2eefd.png)


* 场景的调用通过显式地传入__scene传参，参数值为场景Key,在创建场景的时候自动生成，也可以编辑更改，同一接口下的场景Key不可重复；

* 响应内容通过编写json来设置，json格式不符会在格式化或者保存时报错；