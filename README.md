# personal-website

拜托了布同学的个人网站。直接用浏览器打开 `index.html` 即可预览。

## 首页挂绳头像

拖动卡片并松手可让它回摆。点击、轻触或用键盘聚焦后按 Enter / 空格键可以翻面。

卡片正反面默认共用首页 `.avatar` 的原图，居中裁切铺满卡面，织带为无字黑色。姓名只在下方的粒子标题中显示。

`index.html` 末尾的 `mountLanyard` 可配置正面图 `frontImage`、背面图 `backImage`、织带图 `strapImage` 和摆动参数。竖卡宽高比为 32∶45，顶部中央留给扣环。若需双击 HTML 离线预览，请使用内嵌图片地址。通过 HTTP 预览时也可以传入同站图片路径。

`lanyard.js` 使用本地打包的 Three.js 0.185.1（`assets/three-lanyard.min.js`）。浏览器不支持 WebGL 时会显示原头像。开启系统的“减少动态效果”后，卡片保留拖动与翻面，关闭入场和微风摆动。
