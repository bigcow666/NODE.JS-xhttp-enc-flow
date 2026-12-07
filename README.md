# Node.js 纯净版部署指南

## 1. 各文件作用与用法说明

* **`index.js`（主运行脚本，唯一需要上传到容器的文件）**：无注释纯净主程序，待隐藏的配置、下载地址和协议参数已用 AES-256-GCM 加密后内嵌在文件内（密钥随密文一同内嵌），没有单独的字典或密钥文件。启动后先递归扫描并清理可能残留的 `gen.js`（先尝试 `0o755` 改权限再删除），解密内嵌字典，按需下载核心与隧道程序，通过 `stdin:` 内存管道启动核心（不留明文 `config.json`），将生成的凭证 Base64 编码存入 `.cache`，并在控制台输出 Base64 节点链接。

---

## 2. 安装 curl（若提示 curl 未找到）

* **手机 Termux**：
  ```bash
  pkg update -y && pkg install -y curl
  ```
* **Debian / Ubuntu**：
  ```bash
  apt update && apt install -y curl
  ```
* **Alpine Linux**：
  ```bash
  apk add --no-cache curl
  ```
* **Windows**：系统自带 `curl.exe`，无需安装。

安装完成后运行 `curl --version` 确认可用。

---

## 3. 拉取 index.js 到 Download 目录

### 手机 Termux

1. 首次使用先执行并点“允许”：
   ```bash
   termux-setup-storage
   ```
2. 默认源（复制到 `~/storage/downloads/`，即手机 `Download` 目录）：
   ```bash
   mkdir -p ~/storage/downloads && curl -fsSL [https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o ~/storage/downloads/index.js && ls -la ~/storage/downloads/
   ```
3. 国内备用源：
   ```bash
   mkdir -p ~/storage/downloads && curl -fsSL [https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o ~/storage/downloads/index.js && ls -la ~/storage/downloads/
   ```

### 电脑

* **Linux / macOS 默认源（复制到 `~/Downloads`）**：
  ```bash
  mkdir -p ~/Downloads && curl -fsSL [https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o ~/Downloads/index.js && ls -la ~/Downloads/
  ```
* **Linux / macOS 国内备用源**：
  ```bash
  mkdir -p ~/Downloads && curl -fsSL [https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o ~/Downloads/index.js && ls -la ~/Downloads/
  ```
* **Windows PowerShell 默认源（复制到 Downloads）**：
  ```powershell
  $dl = "$env:USERPROFILE\Downloads"; New-Item -ItemType Directory -Force -Path $dl | Out-Null; curl.exe -fsSL [https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o "$dl\index.js"; Get-ChildItem -Force $dl
  ```
* **Windows PowerShell 国内备用源**：
  ```powershell
  $dl = "$env:USERPROFILE\Downloads"; New-Item -ItemType Directory -Force -Path $dl | Out-Null; curl.exe -fsSL [https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js](https://gh-proxy.com/https://raw.githubusercontent.com/bigcow666/NODE.JS-xhttp-enc-flow/main/index.js) -o "$dl\index.js"; Get-ChildItem -Force $dl
  ```

---

## 4. 上传与运行说明

1. 将 `index.js` 上传到容器目录——**需要上传的只有这 1 个文件**；本说明不用传。
2. 启动容器：`index.js` 会先递归扫描并清理残留的 `gen.js`（先尝试 `0o755` 改权限再删除），解密内嵌字典，通过 `stdin:` 内存管道启动核心（不生成明文 `config.json`），并将凭证 Base64 编码存入 `.cache`。
3. 首次启动复制控制台输出的 Base64 节点导入客户端；保存完成后把 `index.js` 中的 `PRINT_TOKEN` 改为 `false` 并重启。
4. **固定隧道回源设置**（填写了 `APP_TOKEN` 与 `APP_DOMAIN` 时）：本地监听为自签证书 **HTTPS + HTTP/2** 回源。在 CF Zero Trust 后台 **Networks -> Tunnels -> Public Hostname** 中，**Service** 直接输入 `https://127.0.0.1:8080`（端口与 `APP_PORT` 保持一致），并在 **TLS 设置**中开启 **`No TLS Verify`** 与 **`HTTP2 connection`**；不要填成 `http://` 明文回源，否则连不上。临时隧道（`APP_TOKEN` 留空）启动参数已自动带 `--no-tls-verify`，无需后台设置。
5. **域名开启 gRPC**（使用固定隧道时）：在 CF 控制台进入该域名 -> **Network**，打开 **gRPC** 开关。不开的话 `stream-up` / `stream-one` 这类长流模式过不了隧道、只有 `packet-up` 能用；开启后 stream 模式才能正常使用。

---

## 5. `index.js` 参数说明

### 基础参数

| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `APP_TOKEN` | `''` | 固定隧道 Token；留空则自动使用临时模式。 |
| `APP_DOMAIN` | `''` | 固定隧道绑定的域名；临时模式留空。 |
| `APP_UID` | `''` | 自定义 UUID；留空则首次启动自动生成并持久化到 `.cache`。 |
| `APP_PATH` | `'/api/v1'` | 传输路径，可按需自定义。 |
| `APP_PORT` | `8080` | 本地回环监听端口，需与回源目标端口一致。 |
| `ENABLE_OPT` | `true` | 是否启用高级流控；若启动报错无法运行可改为 `false`。 |
| `APP_NAME` | `'Node-Service'` | 导出节点的备注名称。 |
| `PING_MIN` | `5` | 内部自访问保活间隔（分钟）；设为 `0` 关闭。 |
| `PRINT_TOKEN` | `true` | 是否在控制台打印 Base64 令牌；保存后建议改为 `false` 静默。 |
| `LOG_LEVEL` | `'error'` | 核心日志级别；排查用 `'info'`，日常用 `'error'` 或 `'none'`。 |
| `SHOW_NET_LOG` | `false` | 是否打印网络隧道原始输出；排查用 `true`，日常用 `false`。 |

### 填充混淆与连接复用参数

| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `ENABLE_PAD` | `true` | `true` 开启填充混淆模式；`false` 关闭。 |
| `PAD_BYTES` | `'100-1000'` | 填充字节长度范围。 |
| `PAD_PLACE` | `'header'` | 填充位置，支持 `'header'` / `'cookie'` / `'query'`。 |
| `PAD_HEADER` | `'Cow-App-Context'` | `PAD_PLACE` 为 `'header'` 时使用的请求头名称。 |
| `PAD_KEY` | `'cow_utm_content'` | `PAD_PLACE` 为 `'cookie'` 或 `'query'` 时使用的键名。 |
| `PAD_METHOD` | `'tokenish'` | 填充生成方式，支持 `'tokenish'` / `'repeat-x'`。 |
| `MUX_CONN` | `'1-3'` | 开启混淆时的最大连接数范围。 |
| `MUX_CONC` | `'1'` | 关闭混淆时的单连接最大并发数范围。 |
| `MUX_REQ` | `'600-900'` | 单连接最大请求次数范围。 |
| `MUX_TTL` | `'1800-3000'` | 单连接最大复用秒数范围。 |
| `MUX_KEEP` | `0` | 连接心跳保活间隔（秒）。 |

### 文件与清理参数

| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `CACHE_FILE` | `'./.cache'` | 凭证持久化文件路径（Base64 编码存储）。 |
| `TARGET_SCRIPT` | `'gen.js'` | 启动时自动提权并递归清理的目标脚本文件名。 |
