# 1\. 下载angular2快速开始源码

[下载angular2快速开始源码](https://github.com/angular/quickstart)

# 2\. 为VS2015配置Typescript

1. 打开`工具|扩展和更新`工具。
2. 在左边选择`联机`。
3. 在右边搜索框搜索`TypeScript`。
4. 选择最新版本的TypeScript包安装。

# 3\. 创建Visual Studio ASP.NET 项目

1. 在菜单中选择`文件|新建|项目`。
2. 选择`模板|Visual C# (或者Visual Basic)|Web`。
3. 选择`ASP.NET Web 应用程序`。
4. 选择`ASP.NET 4.5.2 template|Empty`。

# 4\. 复制angular2快速开始源码到ASP.NET项目文件夹

1. 将源码复制到项目文件夹。
2. 点击`显示所有文件`。
3. 在文件和文件夹`右击|包含在项目中`。至少需包含以下项

  - app文件夹
  - style.css
  - index.html
  - package.json
  - tsconfig.json
  - typings.json

# 5\. 还原程序包

1. 在`package.json`右击`还原程序包`。
2. 如果还原失败，在`视图|输出`里查看信息。
3. 忽略警告信息。
4. 当还原完成时，会有一条信息：`npm command completed with exit code 0`。

  > 当出现类似于`@angular/compiler is not in the npm registry`的错误信息时，说明VS2015正在使用旧版本的npm

  > - `工具|选项`打开选项界面
  > - 选择`项目和解决方案|web外部工具`。
  > - 将右侧的`$(PATH)`入口移至`$(DevEnvDir)`入口上方，指定VS优先使用指定的扩展工具
  > - 点击确定
  > - 重启VS应用更改

# 6\. 修改Typescript配置文件

在`tsconfig.json`中添加`"compileOnSave": true`，退出后重新加载项目

```json
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": true,
    "suppressImplicitAnyIndexErrors": true
  },
  "compileOnSave": true
}
```

# 7\. 生成并运行
