dsh 配置生效边界（2026-11-12 复核；10-29 实测修正旧结论）：① `~/.dsh/profiles/<name>/cordis.patch.yml` 参与 `patchReload: live`，改完**开新会话即生效**；② preset 的 `.mjs`（`~/.dsh/.agent-presets/**`）**改完开新会话即重新 import，不需要重启进程**（2026-10-29 实测证伪旧结论），新加的工具 / preset row 同样要新会话才可见；③ 只有 node_modules 里的 client bundle 仍需重启 dsh 进程；④ `dsh --profile <n> --dump-config` 零副作用，但 **desktop profile 被 Electron 守卫拒绝**（`profile "desktop" is managed exclusively by the Electron application`），只能源码 grep + `~/.dsh/storages/tools/dump-desktop-config.ps1`。
§
dsh 记忆分层（2026-09-30 实测定论）：① canonical 语料是 reasonix 的 md fact（~/.reasonix/memory/**），经 ~/.dsh/storages/tools/memory-to-mnemon.py 只落到 memory-spaces（durable-evidence Source，~/.mnemon/data/default/mnemon.db）→ 只在 mnemon_recall 命中时进上下文，不常驻。② 常驻层是 runtime Source（~/.mnemon/runtime/{memories.json,USER.md,MEMORY.md}），容量 user 4096B / memory 10240B（dsh-mnemon-source-runtime 的 userLimitBytes / memoryLimitBytes 可覆盖，上限 1MB），只能用 mnemon_runtime_memory 写，两个 md 是生成投影、禁止直接编辑。③ 写入纪律：新 fact 先写 reasonix 语料（memory_remember，自动 sync 进 mnemon）；只有「每轮都必须知道」的才另写 runtime hot memory。④ 2026-09-30 补的缺口：REASONIX.md 已纳入 python 扫描（tag src:reasonix-root），memory_profile 已进 promoted resident 集（tool-bootstrap.mjs 的 RESIDENT_MEMORY_TOOLS），画像三条（身份/协作教学协议/当前学业阶段）已 compact 进 USER.md。
§
dsh web_search 形态（2026-11-12 复核）：provider = `local-wiki-github`（自建插件 `D:/Toolbox/goat-gateway/dsh-plugin-local-search`，web/desktop/headless 三端共用 symlink bundle）。三源**并发聚合**（不是 fallback），rank `github(0) > deepseek(1) > wiki(2)`（wiki = Linux 侧 PocketWiki `100.79.96.82:8810`），maxResults=8 时配额 3/3/2。**key 已于 2026-11-08 迁到专用 env `DEEPSEEK_SEARCH_API_KEY`**（勿与主 API key 复用）；该插件是自定义过的，升级 / 重置时不要覆盖。缺 key 触发 600s 熔断并降级（github / wiki 照常）。
§
本机网络是「分层可用」而非「无外网」（2026-10-02 实测，修正此前错误结论）：① CLI（curl / python-urllib / git）不读 WinINET system proxy，打 huggingface.co / google.com → http_code=000 exit 28，因为 DNS 被 GFW 注入（同一域名多次解析得到 104.31.142.88 / 75.126.164.178 / 96.44.137.28 等互相矛盾的地址，IPv6 夹 2a03:2880:...:face:b00c），DoH 亦被封（cloudflare-dns.com → curl(35) Connection was reset）。② 浏览器（Edge / headless puppeteer）读 system proxy → 走 DevSidecar（127.0.0.1:31180/31181，常驻 5 个 dev-sidecar.exe）→ 外网站点可达（HF / GitHub 均 200）。⇒ 需要联网核实外网时优先用 puppeteer + Edge，不要用 curl，也不要假设「没有外网」。
§
用户（2026-10-04）明确批评排查命令过慢，原话：「效率太低了,你这命令太慢」。本机排查约定：单次进程内跑完、优先 cmd 内置命令取数据、并行 tool call，避免多次冷启动 powershell.exe 与写文件再绕一圈读。
§
用户要求（2026-10-22）：「记得先备份世界再做改动和读取」——对 Minecraft 存档（如 saves\机械动力）做任何改动或读取前，先 robocopy 备份到 D:\MINECRAFT\_backup\saves-机械动力-<yyyymmdd>，并校验 src/dst bytes 与文件数一致后才动手。
§
学习文档投递（2026-11-12 最终口径）：**双端落盘** —— Windows `D:/Desktop/课程文件/待处理文件夹/{数学,计算机}` + Linux 天阙机 `~/桌面/待处理文件夹/`（SSH host `tianque`，Linux 端 `DISPLAY=:1` xdg-open，.md 默认 marktext）。**图片一律 base64 内嵌**（11-12 B 方案定案，避免 md 移动后相对引用失效），保留 `.src.md` 源文件与 `mdimg.py` 打包。交付前跑技能自带的自检清单，图内文字与正文同等核对。
§
升级 dsh 后，"插件已安装"≠"插件已生效"。必须对每个插件验证它在真实调用链上产生的副作用（bili 看 nudge/usage 日志、hook 型插件看是否有拦截记录），不能只看版本号对齐、文件存在、dump-config 里有声明。2026-10-26 教训：Linux 升 0.2.1-rc.3 时只核对了装配清单，结果 bili 0 session / 0 nudge，用户发现压缩没工作；Windows 保持 rc.2 一直正常。行为型插件的失败方式是静默的——不报错、不崩溃、只是不干活。
§
dsh-reasonix-agent 仓库（2026-10-26 由 reasonix 改名；public / master）既是配置备份镜像，也承载经验库 `kb/`（13 篇，入口 `kb/00-index.md`）。本地检出 `D:\Desktop\工具箱\reasonix-ops\repo`，该目录已降 Low IL ⇒ agent 可在此直接 commit/push。维护纪律：① 改 repo 只用精确路径 `git add <file>`，**禁用 `git add -A`**（工作树不完整时它等于删除指令，曾误删远端 kb/）；② commit/push 后必须做内容断言 `git show origin/master:<path> | grep -c <记号>`，因为「push 成功」≠「内容还在」。动手前按域查 kb：备份/Git → `kb/08`，Windows 写不进文件与计划任务 → `kb/09`，配置与重启边界 → `kb/02`，方法论 → `kb/01`。
§
翻译/技能类任务：遇到 /learn-translate 未收录的情况先自行判断并补进技能，实在不行才最后询问用户；不要中途反复请示。
§
并行派 subagent 时必须主动巡检卡死，不能只 sleep 被动等：约 45 分钟无产出（无文件增长/无回执）就 send_message 探活，约 90 分钟仍无落盘就 interrupt_agent 后重新派发；每轮唤醒先 list_agents 核对 running 名单。用户原话：「你还要注意可能有子agent卡死啊」。
§
用户规定的 subagent 并发上限：复杂任务最多 3 个并行，简单任务最多 32 个并行；派发时按任务复杂度分配，不要一律用同一个并发数。
§
硬件与系统档案（磁盘 SSDPEKKF010T8L、/media/OS 课程文件与 linux-home/课程资料）、PowerShell 5.1→7 边界与 dsh pwsh tool 的 resolvedPwshPath 缓存、开源记账纪律（star-audit.py）——细节已下沉 vault，需要时 mnemon_recall：`机器硬件与双系统路径档案-20261107`、`windows-powershell-5.1-vs-7-与-dsh-pwsh-tool`、`rule-star-open-source-usage`。
§
学科学习者档案 = 14 个独立 Memory Space（实分析/线代/概率/离散/算法/CSAPP/信号/数电/学术英语/Python/高数/物理/ML/学业规划，共 597 条，含 59 条本地素材：TBB 翻译工程、100b 笔记迭代、18.065 详解模板、素材库存）。记的是「他在这门课怎么问、卡在哪、到哪个层次 L0–L4」，不是知识点。回答任何专业题前先 mnemon_recall 对应学科；全表与 bodyId 见 ds_distill.py 的 SUBJECTS。
§
双机事实按 hostname / cwd 判，勿假设单机（2026-11-12 复核；旧条目「日常就是 Linux 桌面」已作废）：① **天阙九泉 = Windows 11 主力**（`C:/Users/27063`，pwsh 7，Edge/Firefox + DevSidecar 代理，dsh web :3080）；② **TianQue = Linux 桌面**（`/home/tianque`，snap Firefox，dsh-web / goat-gateway / dsh-tunnel 是 `systemctl --user`，重启要 `XDG_RUNTIME_DIR=/run/user/$(id -u)`）。动手前先确认 cwd 与 hostname；路径类结论必须带主机前缀。
§
`~/.dsh/storages` 在 Windows/Linux 两机之间同步：不要在其中放记录本机绝对路径的状态文件（对端会读到并误判 "already applied"）；此类状态按 `platform.node()` 分文件名，路径用环境变量覆盖（如 `GATEWAY_MJS`）。另：Linux 侧 dsh-web / goat-gateway / dsh-tunnel 等是 `systemctl --user` unit，重启要 `XDG_RUNTIME_DIR=/run/user/$(id -u)`，sudo 仅对 hotspot 两个脚本免密。
§
会话 / 计划机制（2026-11 现状）：`~/.dsh/plans/<session-id>.md` = per-session 计划，plan-anchor 每步重注入前 30 行，是「下一步」的唯一写入点（不要往 PLAN.md 或公共档案写）；`~/.dsh/PLAN.d/<任务>/` = 一任务一目录（`PLAN.md` 判据 + `archive.md` verbatim 原始档案），总索引 `PLAN.d/INDEX.md`；全局 `~/.dsh/PLAN.md` 只留铁律 / relay / 当前目标 / 索引 / 已知未决。
§
DeepSeek 网页端会话库（2026-11-12 首次纳入画像分析）：`~/.reasonix/global-workspace/deepseek_data/all_sessions.json`（2464 会话，2025-01 → 2026-11）+ `raw/<id>.json`（全量消息；正文在 `data.biz_data.chat_messages[].fragments[type=REQUEST].content`，**不是 content 字段**）+ 渲染页 `pages/DS_*.md`（252 页）。抓取端 `~/deepseek-scrape/{list_sessions.cjs,bulk_fetch.cjs}`（puppeteer + msedge channel，userToken 会过期需人工登录一次），合并按 message_id 级并集。口径：元数据只有 `updated_at`（unix 秒），没有 created_at。
§
kill dsh 的 subprocess runner（`dsh-subprocess-local/lib/runner.js`）会**连带杀掉它历史上启动的一切** —— runner 用 job object 管进程树，`start-quota-http.vbs` / `wscript` 之类「脱离」的孙子进程 ppid 变了但 job 归属没变。实测 2026-11-13 02:13：kill PID 26964 → quota-http 服务 9068 一起死，8790 拒绝连接。恢复：`cd /d/Toolbox/goat-gateway && wscript.exe //nologo start-quota-http.vbs`。⇒ 杀 runner 前先列子孙进程，确认里面没有常驻服务。另：runner 空壳多数会在几十秒~几分钟内自己退出，只有极少数真卡死（判据：存活 >1h 且无子进程）。
§
本机下载通道（2026-11 实测，先查再动手）：GitHub 文件/clone 走 `https://ghfast.top/https://github.com/...`（0→53~1842 KB/s，git insteadOf 已配；私有仓库要先 unset）；PyPI 走 mirrors.aliyun.com/pypi/web/simple/（1.3~1.6 MB/s）；HF 设 HF_ENDPOINT=https://hf-mirror.com。⚠️测速别用小文件/302 重定向（speed_download 会假报 ~1 KB/s），要用实体大文件下 12-15s 算 size/time。出口是随身 WiFi（不能换），国内快、国际分钟级波动；hosts 优选收益 ±5 KB/s 远小于波动，别指望它救 GitHub 网页。
§
设备补充：另有一台华为 MatePad 10.4 英寸平板（用于输入法/相机类问题排查，2026-11-16 首次出现）；主力仍是机械革命笔记本双系统。
§
中文笔记/讲解文档落盘路径（2026-11-19 用户定稿，覆盖此前约定）：两端都用 `桌面/待处理文件夹/<学科>/<课程>/<子类>/`，如 Linux `/home/tianque/桌面/待处理文件夹/数学/实分析/课程问题/`、Windows `C:/Users/27063/Desktop/待处理文件夹/数学/实分析/课程问题/`（realpath 为 `/media/OS/linux-home/桌面-待处理文件夹/`）。必须落到第三级，不许停在学科根目录；子类沿用目录里已有名字，不另造同义词。`桌面/课程文件/待处理文件夹/` 已废弃。技能 learn-translate 的 A2 节已同步。
§
边界（2026-11-20 用户发火纠正）：`~/.dsh/.env` 的 `DEEPSEEK_SEARCH_API_KEY` 是他官方 DeepSeek 账号的钱，**只允许被 dsh web_search 的 deepseek 源自用**，其余一律走 Command Code GOAT（`COMMANDCODE_API_KEY` / goat gateway `127.0.0.1:8788`）。禁止擅自用官方 key 发测试请求、跑 probe、做实验（我 11-20 为验证搜索计费擅调了 2 次 `/anthropic/v1/messages`，花掉约 0.0155 元被制止）。需要验证计费/额度时：读文档、读源码、查控制台用量页，或先征得同意再动 key。
§
改稿/写作中发现的通用经验要「随写随更新」进 learn-translate 技能真身 `C:\Users\27063\ai-skills\learn-translate`（`.dsh/skills`、`.reasonix/skills` 都是指向 `ai-skills` 的 symlink，改一处即全局生效），不必先问是否写进技能。
§
用户定（2026-11-30，明确指令）：不管做什么，不要做重复工。派活/开工前先查三件事——①历史（git log --grep + 对可疑 commit 看 --stat 改的到底是什么，标题不可信）②占位（grep '[未定位]|TODO|待补|待裁'，占位=做过但产物丢了，须对齐而非另起）③已有产物（图看 alt：fig_<书页>_p<pdf页> 为原书插图，mine_*/two-panel/dual.gif 为自绘；注看既有 [note] 标题）。派活 prompt 须写明「已有的 X 在哪、本次新增的是 Y、不重叠的证据」。
