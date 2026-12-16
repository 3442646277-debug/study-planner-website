# 学习规划台官网 · Gitee 发布与修改教程

这份教程按顺序做就行。全程只需要在 Gitee 网页上点鼠标，不用装 Git，也不用敲命令。

官网一共 7 个文件：`index.html`、`config.js`、`icon.png`、`screen-today.webp`、`screen-plan.webp`、`screen-stats.webp`、`screen-life.webp`。图片和网页都放在同一层，上传时一起拖进去即可。

---

## 一、把官网文件放到 Gitee 仓库

1. 打开浏览器，登录 Gitee，进入你的「学习规划台」仓库。
2. 确认仓库是**公开**的：点仓库顶部的「管理」→「基本信息」→ 找到开源/公开设置，设为公开并保存。Gitee Pages 只能部署公开仓库。
3. 回到「代码」页面，在文件列表右上方找到「上传文件」（有的页面显示为「添加文件」里的上传）。
4. 打开你解压后的「官网」文件夹，选中这 7 个文件，一起拖进上传区域：
   - `index.html`
   - `config.js`
   - `icon.png`
   - `screen-today.webp`
   - `screen-plan.webp`
   - `screen-stats.webp`
   - `screen-life.webp`
5. 页面会提示是否覆盖已有的 `index.html` / `config.js`，选择覆盖。
6. 在下方的提交说明里填「添加官网」，点「提交」。
7. 回到仓库首页，确认根目录能看到 `index.html`、`config.js` 和 4 张 `screen-*.webp`、`icon.png`。

> 如果仓库根目录以前有 `README.md`、`README.en.md`，不用删，不影响官网。

---

## 二、开启 Gitee Pages（生成官网网址）

1. 在仓库顶部菜单点「服务」→ 找到「Gitee Pages」。
2. 部署分支选 `master`，部署目录保持 `/`（根目录）。
3. 点「开始部署」或「部署」。
4. 第一次使用 Gitee Pages 可能需要完成**实名认证**，按页面提示操作即可；认证完成后回来再点一次部署。
5. 等待几十秒，页面会显示官网地址，一般是：

   `https://你的Gitee用户名.gitee.io/仓库名`

6. 如果页面上有「强制 HTTPS」，建议打开。

把显示出来的网址复制保存，这就是以后发给用户的官网链接。

> 以后每次改完文件，Gitee Pages 不会自动刷新，要回到「服务 → Gitee Pages → 更新」点一下，等几十秒再刷新官网。

---

## 三、把 3 个安装包放到「发行版」，拿到下载链接

1. 打开「学习规划台1.4.4-发行版附件.zip」，解压出 3 个安装包：
   - `StudyPlanner-1.4.4-Windows.exe`
   - `StudyPlanner-1.4.4-arm64.apk`
   - `StudyPlanner-1.4.4-armv7.apk`
2. 回到 Gitee 仓库首页，点右侧栏的「发行版」→「创建发行版」（或仓库顶部菜单里的「发行版」）。
3. 填写：
   - 标签：`v1.4.4`
   - 发行版标题：`学习规划台 v1.4.4`
   - 发行版介绍：可以写「学习规划台 v1.4.4，支持 Windows、Android arm64、Android armv7。」
4. 在「附件」区域，把上面 3 个安装包全部上传（文件不大，等上传完成）。
5. 点「发布发行版」。
6. 发布成功后，在发行版页面能看到 3 个附件。分别**右键附件名 → 复制链接地址**，得到 3 个下载链接，格式类似：

   `https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-Windows.exe`

   `https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-arm64.apk`

   `https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-armv7.apk`

> 如果右键复制不到，也可以先点一下附件让它开始下载，再在浏览器下载列表里右键复制下载链接。

---

## 四、把下载链接填进 config.js

1. 在 Gitee 仓库里点开 `config.js`。
2. 点右上角「编辑」。
3. 只需要改双引号里面的内容（把空引号换成刚才复制的链接）：

```js
  /* ① Windows 电脑版安装包下载链接（.exe） */
  windowsUrl: "https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-Windows.exe",
  windowsSize: "约 3.3 MB",

  /* ② Android 手机 / 平板（推荐）：arm64 安装包下载链接（.apk） */
  androidArm64Url: "https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-arm64.apk",
  androidArm64Size: "约 5.7 MB",

  /* ③ Android 老设备（32 位）：armv7 安装包下载链接（.apk） */
  androidArmv7Url: "https://gitee.com/你的用户名/仓库名/releases/download/v1.4.4/StudyPlanner-1.4.4-armv7.apk",
  androidArmv7Size: "约 4.3 MB",
```

4. 顺便可以把下面几项也填上（不填也能正常用）：
   - `buyUrl`：购买或获取激活码的链接（微店、闲鱼、微信文章等），填了官网会显示「前往购买 / 获取激活码」按钮；留空则提示用户联系分享者。
   - `contact`：微信号等联系方式，填了会显示在购买说明里。
   - `repoUrl`：Gitee 仓库地址，填了页脚会出现「Gitee 仓库」链接。
5. 点「提交」，再回到「服务 → Gitee Pages → 更新」。
6. 打开官网，点一下三个下载按钮，确认能正常下载；如果按钮是灰色的，说明 `config.js` 里对应的链接还没填好或多了空格。

---

## 五、以后发新版本怎么改

只改 `config.js`，不用动 `index.html`：

1. 把新安装包上传到新的 Gitee 发行版（例如标签 `v1.4.5`）。
2. 打开 `config.js` →「编辑」。
3. 把 `version` 改成 `"1.4.5"`，`updated` 改成发布日期。
4. 把三个下载地址里的版本号和文件名换成新的（文件大小顺手改一下）。
5. 提交后，去「服务 → Gitee Pages → 更新」。

---

## 常见问题

**Q：上传时提示文件太大？**
A：官网文件一共只有 300 多 KB，正常不会。安装包不要传到仓库根目录，放到「发行版」附件里。

**Q：打开 Gitee Pages 显示要实名认证？**
A：按页面提示完成认证，认证通过后再回来部署。Gitee 免费 Pages 需要实名。

**Q：Gitee Pages 点“更新”后网页没变？**
A：等 30–60 秒，按 `Ctrl + F5` 强制刷新浏览器；还不行就再点一次更新。

**Q：下载链接点开是 Gitee 登录页？**
A：仓库必须是公开的，发行版也要在公开仓库里发布。检查仓库「管理 → 基本信息」是否公开。

**Q：官网能放备案号吗？**
A：可以。如果以后有了 ICP 备案号，把号码发给会改网页的人，在 `index.html` 页脚加一行即可。

**Q：页面显示“下载链接待配置”？**
A：说明 `config.js` 里对应的链接还是空的，或者链接前面多了空格、少了 `https://`。