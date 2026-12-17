# 南京的水 · Maki 栏目页（可直接部署）

这是给你的个人站 `hao-cj.github.io/maki-site` 准备的「03 南京的水」页面，
照片已经打包在里面了，不用再往 Codex 里传图。

## 里面有什么

- `index.html` —— 页面本体（样式都在这一个文件里，没有依赖）
- `images/nanjing-nine-grid.jpg` —— 你那组九宫格，已压到 1400px，网页加载不卡

## 怎么部署（GitHub Pages，两步）

1. 把整个 `maki-nanjing-water` 文件夹放进你的仓库根目录，
   可以改名为 `nanjing-water`（改名后链接就是 `hao-cj.github.io/maki-site/nanjing-water/`）。
2. 提交并推送。等一两分钟，打开上面的链接就能看。

然后在首页导航或「旅游」分类里加一个链接指向它就行。

## 想让 Codex 接着改，把这段发给它

> 我仓库里新增了 nanjing-water 文件夹，里面是 index.html 和 images/。
> 请把首页导航里加一个「南京的水」链接指向 ./nanjing-water/，
> 并让这个页面的配色、字体和首页保持一致。不要改动 images 里的图片。

## 想换成九张原图时

把九张原图放进 `images/`，命名为 `01.jpg` 到 `09.jpg`，
再告诉 Spark 或 Codex 把九宫格换成逐张排版即可，文案顺序已经写在页面里了。
