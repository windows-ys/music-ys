# YS Music

一个**免登录、纯静态**的在线音乐播放器，搜到就直接播。可直接托管在 GitHub Pages（仓库名 `music-ys`）。

## 音源

默认使用 **GD Studio 公开音乐接口**（`https://music-api.gdstudio.xyz/api.php`），默认平台为网易云音乐：

| 动作 | 参数 | 返回 |
|---|---|---|
| 搜索 | `types=search&source=netease&name=关键词&count=20&pages=1` | 歌曲数组（id / name / artist / album / pic_id / lyric_id） |
| 播放地址 | `types=url&source=netease&id=ID&br=320` | `url`、`br`、`size` |
| 封面 | `types=pic&source=netease&id=pic_id&size=300` | `url` |
| 歌词 | `types=lyric&source=netease&id=lyric_id` | `lyric`（LRC）、`tlyric`（翻译） |

选它的原因：无需注册、无需 key、无需登录、无需后端，浏览器直接跨域请求，而且能搜网易云曲库，自带封面与 LRC 歌词。

> 这是第三方中转接口，**不绕会员 / DRM**，上游不给播的歌它也不会变出来；接口也可能限流或调整。站点已在「设置」里支持自定义接口地址，接口不稳时可换成自建的 Meting / NeteaseCloudMusicApi 服务，格式保持 `?types=...` 即可。

## 界面

Aurora Glass 设计：悬浮播放坞、桌面侧栏导航、玻璃卡片、渐变氛围光与噪点纹理、唱片与波形装饰、骨架屏、微交互。氛围光会尝试取当前封面的平均色（跨域封面取不到时静默回退默认紫）。

- **沉浸播放页**：点播放坞封面或侧栏「正在播放」打开，大封面、波形、歌词、控制与进度一屏搞定
- **响应式**：桌面侧栏，移动端顶部标签栏 + 底部播放坞，均无横向溢出
- 尊重 `prefers-reduced-motion`，PWA manifest 已配好，可「添加到主屏幕」

## 功能

- 搜索：输入自动搜（防抖）、回车/按钮立即搜、热门词快捷搜、加载更多分页
- 播放：播放/暂停、上一首/下一首、拖动进度、音量、顺序/随机/单曲循环
- 队列、LRC 歌词同步高亮（带翻译）、封面按需加载（滚动到视野才取）
- 收藏与最近播放存 `localStorage`，设置只在本机
- 音质 128k / 192k / 320k / 无损 16bit / 无损 24bit
- 平台切换：网易云 / QQ音乐 / 酷我 / 酷狗 / Bilibili
- 键盘快捷键（空格播放、←→ 快退快进 5 秒、Esc 关面板）

## 部署到 GitHub Pages

1. 新建仓库，名字填 `music-ys`（Public）。
2. 把本目录所有文件推上去：

```bash
cd music-ys
git init
git add -A
git commit -m "init: YS Music"
git branch -M main
git remote add origin https://github.com/你的用户名/music-ys.git
git push -u origin main
```

3. 仓库 **Settings → Pages → Build and deployment → Source** 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
4. 等一两分钟，访问 `https://你的用户名.github.io/music-ys/`。

无需构建命令、无需 Node、无需 `.github/workflows`。`.nojekyll` 已放好，避免 GitHub 的 Jekyll 处理静态文件。

## 本地预览

浏览器直接双击 `index.html` 也能看界面，但建议用本地服务器（更接近线上环境）：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 目录

```
music-ys/
├── index.html          页面结构
├── css/style.css       样式与响应式
├── js/store.js         本地存储（收藏/最近/设置）
├── js/api.js           音源适配层 + LRC 解析
├── js/player.js        播放核心（队列/解析/控制）
├── js/app.js           界面与交互
├── favicon.svg
├── manifest.json
├── .nojekyll
└── README.md
```

## 常见问题

**搜得到但点播没声音？**
浏览器要求用户手势才能播放音频，再点一下播放键即可。另外无版权 / VIP / 数字专辑曲目上游会返回一段约 10 秒的「暂无版权」语音提示，页面会弹提示，换歌或降音质试试。

**控制台报 Mixed Content / CORS？**
GitHub Pages 是 HTTPS，代码已把 `http://` 音频直链统一改写成 `https://`。若上游不支持 HTTPS，只能换接口地址。

**接口连不上？**
设置 → 接口地址，换成自建服务；搜索/歌词/封面失败时会静默降级，不影响已有播放。

**能商用吗？**
不建议。音源来自第三方公开接口，曲目版权归各平台与权利人所有。本项目仅供个人学习与非商业使用，请遵守相关法律法规及平台条款。
