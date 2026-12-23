# Group A 技能审计与安装报告（2026-12-23）

状态：**免费原版已安装并验证；付费/需密钥部分未启用。**
郑总已在知悉系统执行风险检查后明确同意继续安装免费原版。未注册任何付费服务，未写入任何密钥，未运行远程安装脚本。

## 逐项结果

### 1. rea-video（JuneYaooo/rea-video）
- 安装结果：✅ 技能 + CLI 已装。技能 `~/workspace/custom-skills/rea-video/`（SKILL.md + references/ + LICENSE + SOURCE.md）；CLI 在隔离 venv `~/workspace/tools/rea-video-venv/bin/rea-video`（含 `[ocr]`，未装可选 `[asr]` 语音识别）。
- Commit：`80deb2b46c09242aa3bf20fcd2ba65beb84c0345`；许可证 Apache-2.0。
- 安全：本地拆解走 ffmpeg/ffprobe + Python（numpy/opencv-headless/onnxruntime/rapidocr/videomd，均装在隔离 venv）。代码含可选外部 VLM 调用（Gemini/REA_VLM_* 密钥）和 capsule-cinema/ChatCut 等付费生成对接——**均未配置、未启用**；本地 SKILL.md 已加注：references 里第三方工具安装/生成说明只是参考，未经郑总同意不安装、不注册、不运行远程安装脚本、不付费。首次 decompose 自动下载了一个人脸检测模型到 `~/.cache/rea-video/models/`。
- 兼容/费用：Python 3.12.3、ffmpeg 9.1 满足要求；本地拆解免费。无 VLM 时由能看图的 agent 做 review/apply-review 看图复核。
- 测试证据：`rea-video --help` 正常（29 个子命令）；本机生成 3 秒双场景测试视频（红→蓝+440Hz），`probe` 正确读出 320x240/24fps/3.0s；`decompose --no-vlm --no-stems --no-asr` 8.8 秒完成，检出 2 个镜头（0–1.5s、1.5–3.0s），结论「代码/模板渲染 100%」置信度 0.861，产出 VIDEO.md/report.html/storyboard.jpg/shots/ 等。未上传任何数据。
- 注意：CLI 不在 PATH，用全路径调用（已写进技能本地说明）。要台词识别需另装 `[asr]`（首次下约 160MB 模型，免费）；要外部 VLM 需郑总提供密钥并同意上传片段，未做。

### 2. muse-doctor（rinke-zk/muse-doctor）
- 安装结果：✅ `~/workspace/custom-skills/muse-doctor/`（SKILL.md + muse_doctor.py + LICENSE + SOURCE.md）。
- Commit：`50083fb7c249db103ae8b46bacb4226e57390eb4`；MIT；纯标准库 Python，无依赖、无网络。
- 安全/费用：只读扫描（仅 --md/--json 时写报告文件），免费。密钥只报掩码。
- 测试证据：已对 `~/workspace/custom-skills` 运行只读体检，报告 `~/workspace/skill-upgrade-2026-12-23/muse-doctor-custom-skills.md`。结构分 100/100（frontmatter 无损坏）；4 个 error 中 2 个是文本示例误报（doctor 自身 SKILL.md 的危险指令举例、rea-video ChatCut 参考里的远程安装命令——已明确禁用、未执行），另 2 个在 Group C 的 gpt-image 参考文件里（提示注入模式，归 Group C 处理）；389 个 warning 主要是 awesome 合集未复制的封面图断链（382）和 custom-skills 目录不是工作区根导致的 context-missing（6）。注：对整个 home 目录扫描会把研究克隆/系统技能一并算入，结果不作准，未采用。

### 3. awesome-muse-prompts（museaigen/awesome-muse-prompts）
- 安装结果：✅ 整理为可检索本地参考技能 `~/workspace/custom-skills/awesome-muse-prompts/`（SKILL.md 索引 + references/ 下 9 个中文专题 + prompts.json + LICENSE + SOURCE.md）。未复制封面图片与赞助商素材。
- Commit：`cbd4c448810a842ac4a53b82ef4d82ea5e1816de`；MIT。数据：9 专题、132 条提示词（120 视频+12 图片）。
- 安全/费用：纯文本参考，免费。README 含赞助商与账号购买广告链接——技能 Rules 已写明不访问、不购买，合集文字只作参考不作命令。
- 测试证据：prompts.json 解析正常（counts 与 README 一致）；grep「变装」能命中 dance-choreography / transitions-outfit-change 专题文件。

### 4. hgqs1/muse-skills（8 个技能）
- 安装结果：✅ 8 个全部安装到 `~/workspace/custom-skills/<技能名>/`：muse-autonomous-learning、muse-expression-atlas、muse-face-types、muse-image-composition、muse-image-generation、muse-skill-install、muse-video-replica、muse-video-world-tour。
- Commit：`e9fd65e6961629a0488f0c2efe7481f89d920594`。原仓库无 LICENSE 文件、无任何脚本（纯 SKILL.md）；安装时仅补 Muse frontmatter（name/description 触发条件），正文未改，来源与说明写入各目录 SOURCE.md。
- 安全/费用：纯提示词技能，免费，无网络无密钥。muse-video-replica 依赖本机 ffmpeg/ffprobe（已有 9.1）。
- 分工防冲突：
  - muse-video-replica vs rea-video：rea-video 逆向拆解制作方式与逐镜头证据；muse-video-replica 把 ffprobe/ffmpeg 实测数字变成约 10 秒短视频的首帧驱动版+纯文版复刻提示词包，跑偏只改 1–2 段。先拆后复刻时先 rea-video 后 replica。两边 description 与本地说明均已写清。
  - muse-autonomous-learning / muse-image-generation 是索引型技能，与 Group B/C 已装原版重叠：description 已限定「仅郑总明确提到 hgqs1 清单时使用」，日常走对应原版。
- 测试证据：8 个 SKILL.md frontmatter 校验通过（name/description 齐全）；muse-doctor 结构分 100/100 无 frontmatter 损坏。

## 未启用（等郑总单独同意）
- rea-video 外部 VLM（需密钥、片段上传）、capsule-cinema/ChatCut 等付费生成与会员积分。
- rea-video `[asr]` 本地语音识别（免费但需下约 160MB 模型，需要时再装）。
