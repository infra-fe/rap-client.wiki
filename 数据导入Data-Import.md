# 中文

###  背景

- 对于不同的数据管理平台和不同的rap版本平台之间，能够实现数据便捷的迁移和接口的快速创建

### 说明

* 点击仓库中的`导入`按钮，弹出导入操作窗口

![Import button](https://user-images.githubusercontent.com/13103261/149687983-43efea0b-fba1-4e7c-acf2-8225fc28524e.png)

* 选择数据来源、合并方式，粘贴导入数据，点击`提交`

    1. 数据来源
    > 如果数据来源为swagger或者rap，则支持url或者数据两种方式导入 

    2. 合并方式

    > 如果合并方式选择`新增`，那么将始终创建新接口

    > 如果合并方式选择`覆盖`，那么除锁定接口外，同url与method的接口将进行数据覆盖

# English

### Background

- For different data management platforms and different rap version platforms, it can realize convenient data migration and rapid interface creation

### Manual

* Press the `import` button in the repository page, it will pop the import modal

![Import button Link](https://user-images.githubusercontent.com/13103261/149689253-ef47d455-ad53-46b8-abc9-6a93ab903103.png)

* Select the data resource、merge pattern、past the data, then press the `submit` button；

    1. data resource

    > If the data resource is swagger or rap, it will support url or copy data to import；
  
    2. merge pattern

    > If choose the `Add new` mode, it will always create new interfaces；

    > If choose the `Cover` mode, it will overlaps the same url and method interfaces except the locked