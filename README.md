# 打包成真正的 APK（不需要在自己电脑装任何开发工具）

这个文件夹是一个完整的安卓工程，它做的事很简单：**开一个全屏窗口，加载你的网址**。
编译在 GitHub 的服务器上完成，免费。

装到手机之后：桌面有图标、没有浏览器地址栏、和原生 App 一样。

> 以后我改网页功能，**这个 APK 不用重新打包**——它加载的还是那个网址，改完自动生效。

---

## 步骤一：注册 GitHub

打开 **https://github.com** → Sign up → 用邮箱注册（免费）。

---

## 步骤二：新建仓库

1. 右上角 **+** → **New repository**
2. **Repository name** 随便填，比如 `mybar`
3. 选 **Public**（免费账号必须公开）
4. 下面的 Add README / .gitignore 都**不用勾**
5. 点 **Create repository**

---

## 步骤三：上传工程文件

进入新建好的仓库页面，点 **uploading an existing file**（或 **Add file → Upload files**）。

打开电脑上的 `D:\DSH\cocktail-app\android-build\` 文件夹，**把里面的所有东西全选**，拖进网页的框里：

```
app          （文件夹）
.github      （文件夹，可能是隐藏的，要打开「显示隐藏项目」才看得到）
build.gradle
settings.gradle
gradle.properties
```

⚠️ 如果 `.github` 这个隐藏文件夹拖不上去（很常见），**跳到步骤四手动建**，其它文件先传。

传完点下面绿色的 **Commit changes**。

---

## 步骤四：手动建编译配置（如果 .github 没传上去）

1. 仓库页面点 **Add file → Create new file**
2. 文件名那一栏，输入：`.github/workflows/build-apk.yml`
   （输入 `/` 会自动创建文件夹，这是 GitHub 的特性）
3. 把下面这段整个粘进去：

```yaml
name: build-apk

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: 取代码
        uses: actions/checkout@v4

      - name: 装 JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: 装 Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.7'

      - name: 编译 debug APK
        run: gradle :app:assembleDebug --no-daemon --stacktrace

      - name: 上传 APK
        uses: actions/upload-artifact@v4
        with:
          name: mybar-apk
          path: app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
```

4. 下面点 **Commit changes**

---

## 步骤五：等它编译

1. 仓库页面点顶部的 **Actions** 标签
2. 左边会有一个 **build-apk**，点进去
3. 最新一条记录如果是**黄色转圈**，就是在编译；**绿色勾**就是好了
4. 大概 3～5 分钟

如果显示**红色叉**，点进去把红色的报错文字发我。

---

## 步骤六：下载 APK

1. 点进那次绿色的编译记录
2. 页面**最下面**有个 **Artifacts** 区域
3. 点 **mybar-apk** 下载 → 得到一个 zip
4. 解压出来就是 **app-debug.apk**

---

## 步骤七：装到手机

1. 把 `app-debug.apk` 传到手机（微信「文件传输助手」发给自己最省事）
2. 手机上点这个文件
3. 会提示「不允许安装未知应用」→ 点**设置** → 允许这个来源 → 返回 → 继续安装
4. 装完桌面出现金色酒杯图标

---

## 第一次打开要注意

APK 里的数据是**独立的**，和浏览器里那份不通用。

所以第一次打开后：

1. 先在**浏览器**里打开你的网址 → 我的 → **导出备份**
2. 再到 **APK 里** → 我的 → **导入备份**

之后所有数据都存在 APK 里，浏览器那份可以不管了。

---

## 以后想换网址

改 `app/src/main/java/com/mybar/app/MainActivity.java` 第 14 行的 `START_URL`，提交一次，重新编译下载即可。
