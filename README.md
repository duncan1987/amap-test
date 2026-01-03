# 高德地图（AMap）地理编码小页面

一个极简的 HTML 页面：输入地名/地址，返回高德坐标（经纬度），并在地图上打点标记。

## 使用

1. 在高德开放平台创建应用，拿到：
   - `JS API Key`
   - `Security JS Code`
2. 打开 `src/amap-geocode.html`，替换：
   - `YOUR_AMAP_KEY`
   - `YOUR_SECURITY_JS_CODE`

## 本地运行（推荐）

建议用本地 HTTP 服务打开（不要用 `file://` 直接打开），否则可能因为「域名白名单」导致 Key 不生效。

在仓库根目录执行其一：

- Python：
  - `python -m http.server 8000`
- Node（如果你有 npx）：
  - `npx http-server -p 8000`

然后浏览器访问：

- `http://localhost:8000/src/amap-geocode.html`

