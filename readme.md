# hack-k v2 使用说明

AI 自主渗透测试系统（单文件 Windows 版）。双击即用：内置 PostgreSQL、技能库与 Web 控制台，
不需要安装 PostgreSQL / Node.js。

- **程序**：`hack-k_src_v2\hack-k.exe`（约 76 MB，v2.2.0）
- **源码**：暂不公布

> ⚠️ 仅用于**已获授权**的渗透测试。目标范围是唯一硬边界：范围外一律不碰。

---

## 一、快速开始

1. **双击 `hack-k.exe`**
   首次启动会解包内置数据库引擎（约 10 秒），之后每次约 5 秒。
2. **浏览器自动打开** `http://127.0.0.1:8787`
   首次进入是「初始化密码」页：设置登录密码（≥ 8 位），用户名固定为 `hacker`。
3. **配置大模型**：左侧栏 **LLM → 模型配置 → 新建**
   填格式（anthropic / openai）、Base URL、API Key、模型名 → 保存 → **激活**。
4. **新建任务**：左侧栏 **任务 → 新建**，填写目标与测试范围（资产范围）。
5. 平台会自动规划 → 派发 → 执行 → 写回发现，在任务详情页看全过程。

停止服务：关闭黑色控制台窗口，或在窗口里按 `Ctrl+C`。

---

## 二、运行期目录

所有运行期文件都在 `hack-k.exe` 同级的 `tmp\` 下（首次运行自动创建）：

```
tmp\
  pg\        内置 PostgreSQL 引擎与数据
  data\      任务工作区、流量记录、漏洞证据
  skills\    内置技能（可直接在这里改，也可在界面里上传）
  logs\      hacker.log / postgres.log
  jwt.key    登录令牌签名密钥
```

升级：直接用新的 `hack-k.exe` 替换旧文件，`tmp\` 里的数据不会丢。

---

## 三、命令行与环境变量

| 参数            | 默认               | 说明                    |
| ------------- | ---------------- | --------------------- |
| `-addr`       | `127.0.0.1:8787` | Web 监听地址；被占用时自己改到空闲端口 |
| `-proxy`      | `127.0.0.1:8788` | 流量录制代理地址，留空关闭         |
| `-data`       | `tmp\data`       | 数据目录                  |
| `-no-browser` |                  | 启动后不自动打开浏览器           |
| `-version`    |                  | 显示版本后退出               |

| 环境变量 | 说明 |
|---|---|
| `HACKER_PG_DSN` | 指向外部 PostgreSQL（不设则用内置本地库） |
| `HACKK_LAB_DIR` | 靶场工作目录（`labctl` 用） |

默认只监听本机回环地址，局域网内其他设备无法访问。

---

## 四、「深渊咆哮」

**默认模式**：零逐条审批、目标未攻克就不停、失败自动换变体重试、多路线并行。

**深渊咆哮**是任务级的"再放开一层"开关：

- **位置**：任务列表 → 点进某个任务 → **右下角**的圆形按钮「深渊咆哮」
  （任务加载完成后出现；开启后变橙色「已咆哮 · 点击解除」）
- **放开**：
  - RoE 提到 `full-destruction`（破坏性操作 / 爆破 / fuzz / 范围内数据外带全部允许）
  - 清空本任务的操作约束
  - 解除步数与墙钟预算上限，规划并行度拉满
- **不受影响**（代码写死）：**目标范围闸门**、**审计留痕**、**平台自保**
  ——这三样不是"约束"，而是授权边界本身；解除它们就不是打目标，而是打未授权第三方。

> 利用引擎（payload 生成 / 会话 / 模糊测试 / 利用链）需要任务**确认过 RoE**。
> 最省事的办法就是点一次「深渊咆哮」；也可以调 `POST /api/tasks/{id}/roe`（需登录态）。

---

## 五、靶场与评分（可选）

自带一个**不需要 Docker** 的微靶场（SQL 注入 / 上传→RCE / 命令注入 / IDOR，带 flag），
可用来验证平台能力与做基线对比。工具在 `hack-k_src_v2\bin\`：

```powershell
$env:HACKK_MICROLAB_BIN = "<绝对路径>\hack-k_src_v2\bin\microlab.exe"

labctl.exe list                       # 列出全部场景（microlab / DVWA / Juice Shop / WebGoat / crAPI）
labctl.exe up microlab                # 启动 → http://127.0.0.1:8089
labctl.exe truth microlab             # 查看真值与 flag
labctl.exe score microlab --findings findings.json --agent-version v2
labctl.exe replay microlab            # 干净快照重放真值剧本 → 复现率
labctl.exe down microlab
```

Docker 场景（DVWA / Juice Shop / WebGoat / crAPI）需要本机装有 Docker Desktop。

---

## 六、常见问题

| 问题             | 说明                                                    |
| -------------- | ----------------------------------------------------- |
| **不要以管理员身份运行** | PostgreSQL 拒绝以管理员令牌启动；直接双击即可                          |
| 提示缺少侦察工具       | 外部工具（nmap / curl / Python 等）不随程序打包，需本机已安装             |
| 浏览器 MCP 用不了    | 依赖 Node.js 的 `npx`                                    |
| 杀毒软件拦截         | 首次运行会解包并执行 `postgres.exe`，可把 `tmp` 目录加入信任列表           |
| 流量录制不可用        | 录制代理固定用 `127.0.0.1:8788`，该端口被占用时录制不可用（不影响其他功能）        |


---

## 七、目录速览

```
大模型研发\
  hack-k_src_v2\        v2 源码 + 交付物
    hack-k.exe          ← 双击运行
    bin\                labctl / microlab / pgdev / hackkres / hackksmoke 等工具
    README-v2.md        开发与验证细节
  hack-k-design\        技术设计方案
  icon.png              界面与 exe 图标源文件
```
