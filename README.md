# Egress

公网 IP · 分流探针 / Public IP & Routing Probe

轻量、无广告、纯静态的个人出口 IP 检测工具。所有探针都由当前浏览器直接请求目标网站，用于观察本地代理、直连及专项分流规则的实际效果。不需要后端、Worker、数据库、API 密钥或前端框架。

A lightweight, bilingual, browser-side IP and routing probe with no backend or build dependencies.

## 功能 / Features

- 国内与国外出口分别支持 IPv4 / IPv6；只显示成功的协议，两个协议均失败时提供错误提示及手动导入。
- 三个独立的专项探针：AIGC、学术、指定节点。
- 每个成功检测到的 IP 查询归属地、运营商/网络机构、ASN；ASN 所属机构不同时额外显示。
- 对 AIGC 与学术探针，优先展示目标网站 Cloudflare trace 返回的国家地区。
- 打开网页自动检测一次；全局定时刷新默认关闭，手动开启后每 120 秒刷新一次，浏览器记住开关选择。
- 每项均可独立重测；出口检测失败后等待 2.5 秒自动再试一次，与全局定时刷新无关。
- 响应式布局、系统深色模式、中英双语、内嵌与独立 PNG 网站图标。

## 项目结构 / Repository layout

```text
egress/
├── README.md
├── esa.jsonc
└── public/
    ├── index.html
    └── favicon.png
```

`public/` 中的两个文件就是完整网站；`esa.jsonc` 指定 ESA 的静态资源目录。不需要 npm 安装、构建或函数入口。其他静态平台也可以直接托管 `public/`。

## 检测地址 / Probe endpoints

| 检测项目 | 默认地址 | 备用地址 |
| --- | --- | --- |
| 国内 IPv4 | `https://myip4.ipip.net/json` | `https://ipv4.renfei.net` |
| 国内 IPv6 | `https://ipv6.renfei.net` | `https://myip6.ipip.net/json`、`https://myip.ipip.net/json` |
| 国外 IPv4 | `https://api.ipify.org?format=json` | 无 |
| 国外 IPv6 | `https://api6.ipify.org?format=json` | 无 |
| AIGC | `https://chatgpt.com/cdn-cgi/trace` | 无 |
| 学术 | `https://www.science.org/cdn-cgi/trace` | 无 |
| 指定节点 | `https://4.ident.me` | 无 |

归属地与 ASN 数据：优先 `https://api.ip.sb/geoip/{ip}`，缺失时尝试 `https://api.ipapi.is/?q={ip}`。同轮查询相同 IP 时复用请求；仅接受返回 IP 与实际探测地址一致的数据。若接口限流、跨域限制或缺少字段，保留成功检测的出口 IP 并标注缺失信息。

## 自定义 / Configuration

修改 `public/index.html` 中的 `CONFIG` 区域即可，无需修改其他逻辑。比如将学术探针的 `url` 替换为另一家支持 Cloudflare trace 且允许跨域读取的学术站点：

```js
{ id: "academic", title: "学术出站 IP 检测",
  english:"Academic Egress IP",
  url: "https://www.science.org/cdn-cgi/trace", type: "trace" }
```

指定节点默认使用独立的 IPv4 纯文本接口。若更换为 JSON，设置 `type: "json"` 并按需要设置 `ipPath`；如启用 IPv6，调整或删除 `family: 4`。检测接口必须采用 HTTPS 并支持 CORS。请在自己的代理客户端按照检测目标域名设置相应分流规则。

`CONFIG.autoRefreshMs` 默认值为 120000 毫秒；`CONFIG.retryDelayMs` 为 2500 毫秒。

## 阿里云 ESA Pages 部署 / Deploy to Alibaba Cloud ESA Pages

1. 创建 GitHub 仓库（例如 `egress`），将本项目解压后的 **README.md、esa.jsonc、public 文件夹** 上传到仓库根目录并提交至 `main`。不要上传 ZIP 文件本身。
2. 登录 [ESA 控制台](https://esa.console.aliyun.com/)，开通函数和 Pages，进入「边缘计算和 AI → 函数和 Pages → 创建」。
3. 选择「导入 GitHub 仓库」，连接 GitHub 账号并授权本仓库；选中仓库后进入构建配置。私有仓库需要相应授权，必要时搜索仓库名。
4. 生产分支选 `main`（如实际使用其他分支，请选择对应分支）。根目录用默认 `/`，静态资源目录填 `./public`，安装命令、构建命令、函数文件路径全部留空；Node.js 版本保持默认，环境变量无需配置。仓库的 `esa.jsonc` 会优先指定静态资源目录。
5. 开始部署，等待构建部署完成。打开 ESA 预览地址进行验证。官方文档说明平台公共测试域名需要临时鉴权 token，因此长期使用应绑定自己的域名。
6. 在项目详情的域名设置中添加子域名，例如 `ip.example.com`。域名须属于已接入 ESA 的可用站点。NS 接入按控制台记录等待生效；CNAME 接入按控制台提供的记录到 DNS 服务商添加解析。确认 HTTPS 证书正常后访问新域名。
7. 以后修改并提交 `main` 分支，ESA 会自动触发部署。若已存在旧版根目录的静态资源，可改用本仓库的 `public/` 结构，并确保没有旧的构建配置指向其他路径。

官方文档：
- [导入 GitHub 仓库](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/connect-pages-to-github)
- [Pages 构建配置](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/build-pages)
- [自定义域名绑定](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/domain-binding)

## 图标 / Favicon

网页已内嵌 PNG favicon，且提供独立的 180 × 180 PNG 文件。部署后可以在导航网站中引用：

```text
https://ip.example.com/favicon.png
```

## 本地预览 / Local preview

如有 Python，可在仓库根目录运行：

```bash
python3 -m http.server 8080 --directory public
```

然后打开 `http://localhost:8080`。无需安装其他依赖。

## 注意 / Notes

- 此工具只观察各目标域名看到的公网出口 IP；不代表所有同类站点的分流结果，也不能验证机构订阅权限。
- Cloudflare trace 的 `loc` 是 Cloudflare 对访问 IP 的地区判断，不是实际物理位置或 `colo` 数据中心所在地。
- ASN 表示地址的路由自治系统；网络运营商/注册机构与实际订阅机构或最终使用者不一定相同。第三方数据库可能缺失或陈旧。
- 探针会向对应目标站点发起请求，并把检测到的 IP 作为参数发送给第三方归属地/ASN 服务。项目本身不收集或持久化检测结果；第三方服务可能记录请求。若不希望传送这些 IP，可以在配置区将 `geo` 设为空数组，此时不补查 ASN。
- 若浏览器跨域限制或 DNS/代理规则变化，某些探针可能失败；使用页面提供的原始接口链接和手动导入功能诊断。
- IPify 两个协议均失败时只能提示**疑似**网络限制，并不能单凭该结果证明是 GFW 封锁。
