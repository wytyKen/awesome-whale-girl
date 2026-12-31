# 维护手册

本仓库按「发现 → 初筛 → 审查 → 收录 → 记录」管线维护。投稿者请先读[贡献指南](CONTRIBUTING.md)；本文档面向维护者，描述管线细节与既有约定。

## 1. 发现

GitHub 搜索关键词库（每轮按需组合，`sort=stars` 与 `sort=updated` 各扫一遍）：

- 形象词：`大肥鱼`、`dafeiyu`、`鲸鱼娘`、`whale-girl`、`deepseek-chan`、`deepseek 娘`、`蓝鲸`
- 话题：`topic:whale-girl`、`topic:dafeiyu`
- 生态词：`dsh` + 能力/平台名——`qq`、`wechat`、`微信`、`lark`、`飞书`、`telegram`、`bilibili`、`贴吧`、`小红书`、`douyin`、`直播`、`voice`、`tts`、`唱歌`、`翻唱`、`好感度`、`日记`、`朋友圈`、`换装`、`养鱼`、`gacha`、`拟人`、`companion`、`pet`、`persona`、`live2d`
- 外围源：DeepSeek Harness 仓库 Discussions、ruanyf/weekly 自荐帖、上游清单（awesome-dsh-plugin 等）的更新动态。

## 2. 初筛（三条硬线）

1. **相关性**：与鲸鱼娘生态直接相关，或明确服务于角色项目；纯通用、无角色元素的工具有星也不收（先例：知乎搜索 CLI、通用配色主题、usewhale/Whale）。
2. **范围**：任何合法平台均可（QQ、微信、飞书、B 站、贴吧、小红书、抖音、Telegram 等），活动须合法合规。
3. **星数**：参考信号而非门槛——低星但实现扎实可收（先例：dsh-dafeiyu-life，14 星 / 609 文件 / 301 测试），高星但离题不收。

## 3. 审查（只读代码审查）

- **方式**：只读，不下载、不安装、不运行。读文件树（git trees API）、清单（package.json / `dsh.bundle` / exports）、入口与核心源码抽样（头 / 中 / 尾）。
- **代码类标准**：入口、清单、依赖声明互相吻合；核心逻辑完整——无大面积截断、无引用不存在的文件、无未定义调用、无空壳实现。
- **资产类标准**（表情包 / 模型 / 图标）：资产文件真实存在、数量与体积合理、附使用说明；授权不明标「授权待核实」（先例：deepseek-whale-girl-icon）。
- **人设/配置类标准**：提示词与配置实质完整，几行占位不收。
- **结论三分**：PASS（收录）/ BORDERLINE（收录并补标注，或入观察名单）/ FAIL（不收录）。审查可由维护者的自动化代理执行，结论写入 README 脚注。

## 4. 收录与记录

- 条目格式见[贡献指南](CONTRIBUTING.md)；不手写星数与时效信息。
- 每轮更新在 README 脚注追加一行日期记录（新增 / 移动 / 更名 / 审查结论）。
- 提交信息用 conventional 风格（`docs: ...`）。
- 仓库迁移或改名：核实后更新链接（先例：dsh-aurabot-qq → aureth-labs）。

## 5. 观察名单（养一养再收）

- 网易云听歌小簇（ncm-player、dsh-MusicPlayer 等，2–6 星）：涨起来后归入「语音与歌声」邻近分类（2026-12-31 复核仍停留在 0–6 星、自 2026-10-29 后无新推送）。
- 微博方向小件（weibo-wallpaper-dsh-plugin 等，1–2 星；2026-12-09 复核仍停留在 1 星，2026-12-31 全库搜索与上游清单仍未见热度上升或新条目）。
- dsh-plugin-moments：代码完整但 2026-08 后无维护（2026-12-31 复核仍停留在 2026-08-21）；长期无更新则考虑移除。
- Dsh_douyin、ai-biaoqingbao：实现通过审查但无正式 LICENSE，关注授权补充情况（2026-12-31 复核均仍无 LICENSE 且未见新推送）。
- wytyKen/dsh-whale-life：维护者本人规划中的项目，待其示意、基本成熟后再收录（2026-12-31 复核仍为 0 星且未见新推送）。
- Work-Fisher/ai-girlfriend-v2：99★ 但源码仓库不自含运行链（整合包在 Git 外）、无许可证且一次性发布；若补充依赖声明与许可再评估（2026-11-15 审查结论；2026-12-31 复核仍无 LICENSE 且未见新推送）。
- Jack-Cherish/DSQQ：Windows 大肥鱼 QQ 一键安装包（AstrBot + NapCat），Python 安装器与测试代码完整，但仓库无 LICENSE 且分发依赖外部 790 MB SFX 包；待补充许可声明后再评估（2026-11-25 审查结论；2026-12-31 复核仍无 LICENSE 且未见新推送）。
- XCool-603/dafeiyu-live：大肥鱼 3D 骨骼跳舞与抖音弹幕直播系统，服务端与前端代码完整，但无 LICENSE 且仓内直接提交疑似第三方版权音乐与未标明出处的模型/立绘；待清理授权后再评估（2026-11-25 审查结论；2026-12-31 复核仍无 LICENSE 且未见新推送）。
- kinganyi/fish：大肥鱼生命系统（长期记忆与多会话协作层），实现体量完整，但根 LICENSE（Apache-2.0）与 README 徽章（proprietary）及文末「未附开源许可证」声明冲突且偏通用编码协作；待授权与定位明确后再评估（2026-11-25 审查结论；2026-12-31 复核仍停留在 2026-11-26 推送，冲突声明未消除）。
- gmskywalker/deepseek-fat-fish-codex-pet：Codex V2 蓝色大肥鱼动画图集包，纯素材无代码且仓库缺少正式 `LICENSE` 文件，待补充正式许可后再评估（2026-12-02 审查结论；2026-12-31 复核仍无 LICENSE 且未见新推送）。
- xituisuany-max/dsh-client-ui-pet：DSH Web 序列帧大肥鱼桌宠，README 与 `package.json` 标为 MIT，但缺少根 `LICENSE` 与序列帧素材授权说明且依赖外置 `proxy-bridge` 服务，待补齐许可与素材边界后再评估（2026-12-02 审查结论；2026-12-31 复核仍缺根 LICENSE 且未见新推送）。
- Eynnzerr/blue-fish-studio：大肥鱼表情工坊网页制图器，素材来源声明完整（引用 `blue-fish-archive`），但 README 仍自述源码许可证尚未指定且缺根 `LICENSE` 文件，待补充源码 `LICENSE` 后完成树审查再评估（2026-12-02 审查结论；2026-12-31 复核仍停留在 2026-12-02 推送且仍未指定源码许可）。
- azwosile/DeepSeek-whale-girl-3D：Blender 鲸鱼娘 3D 装配与物理绑定归档（代码 MIT，自有工程 CC BY-NC-SA 4.0），但仓内直接包含未确认公开分发权限的外部 `OC5` 参考工程及未附原始授权文件的案例音频，且依赖 6 GB+ Git LFS，待理清外部素材与音频授权后再评估（2026-12-02 审查结论；2026-12-31 复核暂无新推送）。
- sh2234113/feiyu-room-template：Three.js 3D 房间模板与 QQ 桥接工程（代码 MIT，2D 立绘 CC BY-NC-SA 4.0），但仓库直接提交 113 MB 第三方闭源软件安装包（`AI-Manager-*.msi/.dmg`）并禁止非权利人再分发，待移除闭源安装包后再评估（2026-12-02 审查结论；2026-12-31 复核暂无新推送）。
- roseion/dsh-dayu-fish-skin：DSH Web 大肥鱼皮肤与注入脚本，代码 MIT，但仓内混收无原作者署名的本地下载梗图与无正式许可上游素材且直接修改前端 dist，待理清逐图授权后再评估（2026-12-02 审查结论；2026-12-31 复核暂无新推送）。
- YJackie-Li/DeepSeek-chan：神宫凉子 / 霓虹猫免费 VTube Studio 大肥鱼 Live2D 模型仓库，无正式 `LICENSE` 文件且《使用须知》明确禁止二次配布与再分发，暂仅作渠道观察（2026-12-02 审查结论；2026-12-31 复核仍无 LICENSE 且未见新推送）。
- my12yyds/WeChatGirl：Windows 微信鲸鱼娘助手（MIT），源码结构与测试完整，但源码包含针对特定微信版本的 `native-hook` C++ 注入代码，且 Releases 发行安装包内置专有微信客户端程序（2026-12-31 复核已更新至 0.5.15，仍依赖内置微信 4.2.0.12 x64 与 Hook），待评估去专有客户端与非注入方案后再议（2026-12-09 审查结论；2026-12-31 复核未消除边界）。
- 2048Nemo/DeskPet：基于 `boring.notch`（GPL-3.0）改造的 macOS 刘海桌面宠物，工程完整且仓内包含 190 MB（1,799 个）序列帧资产，但文档与许可未交代所内置角色序列帧的原作者、出处及授权范围，待核实并补齐素材授权声明后再评估（2026-12-09 审查结论；2026-12-31 复核暂无新推送）。
- HermitST/dafeiyu-rvc：大肥鱼 RVC v1 演唱与说话双模型（CC BY-NC 4.0，模型权重托管于 Releases / ModelScope），署名链与校验完备，但仓库直接随展示页提交 30 秒商业歌曲《雨爱》原声对比音频且未附原曲/录音授权，待移除第三方商业音频后再评估（2026-12-09 审查结论；2026-12-31 复核仍嵌有该商业原声音频）。
- a2244921700-code/blue-fat-fish-battle：Three.js 蓝色肥鱼大作战 3D 第一人称射击游戏，2026-12-11 已更新至 V1.1.1（补充自定义 `# LICENSE / 版权声明`，声明禁止商业用途或二次分发），但仓内仍直接随库提交从 B 站合集提取的多首第三方 MP3 背景音乐，待清理音频版权边界并明确开源/CC 许可后再评估（2026-12-09 预筛结论；2026-12-31 复核完成）。
- wmx43-code/whale-neuron-memory：16,384 神经元记忆、9 维情感内驱力与 DSH 插件三件套（代码 MIT），架构与评测实现完整，但仓内自带 `c_0120.moc3`（2.1 MB）等 `DS鲸鱼娘` Live2D 模型资源且 README 声称 Live2D 素材均为作者原创绘制，未保留原作上善无形 / ZipZipPipe / 氵六青署名与 CC BY-NC-SA 4.0 许可分层，待补齐素材署名链与许可边界后再评估（2026-12-31 审查结论）。
- yunxiiQwQ/dsh-maid-whale-UI：DeepSeek Harness 鲸鱼女仆纸墨主题与原生 Windows 桌宠（子目录 `maid-whale-webui/LICENSE` 为 BSD-3-Clause），但仓库根目录缺少正式 `LICENSE`、直接提交 45.7 MB Windows 打包二进制（`dsw-drool-helper.exe`），且待机及生成动作衍生自本地 `deepseek-drool` 图集与参考图（`NOTICE` 声明不隐含授权且未附原画师署名），待补齐根许可与素材溯源授权后再评估（2026-12-31 审查结论）。
- Alex213321/dsh-desktop：面向官方 `dsh web` 的 Electron 无边框桌面外壳与动态壁纸皮肤（代码 MIT），工程可用但仓内直接提交逾 100 MB 第三方视频壁纸（`shuimochenpingan.mp4`、`anime-girl.mp4` 等），文档仅声明版权归原作者而未核实逐件出处与再分发授权，待移除或补齐明确视频授权后再评估（2026-12-31 审查结论）。
- GarfieldZhung/DeepSeek-Whale-Girl：Electron 桌面余额与问答看板娘（代码 MIT 且安全边界完备），但 `THIRD_PARTY_NOTICES.md` 明确指出基础角色图取自抖音短链、原作者与再分发许可尚未核实且公开分发前须取得权利人授权，待确认角色图授权或替换为合规素材后再评估（2026-12-31 审查结论）。
- vczh/FatFishFairy：C++ / GacUI Windows 读屏与视觉观察桌面精灵（代码 MIT），代码与单元测试完整，但 README 明确说明仓内 `themes/` 包含从网上下载的 `reference.png` 及据此生成的角色贴图并仅供测试、未附原作者署名与分发许可，待清理未授权角色图片后再评估（2026-12-31 审查结论）。
- dora2114/ai-girls-3d：多 AI 拟人 3D 模型在线展馆与多格式下载索引（DeepSeek 鲸鱼女仆明确按 CC BY-NC-SA 4.0 署名上善无形与 ZipZipPipe），但仓库根目录缺少网站源码 `LICENSE` 文件且其余角色模型（ChatGPT/Claude/千问/Gemini/Grok）在 `NOTICE.md` 中声明尚未逐项核实再分发范围，待补充网站代码许可与理清多角色分发边界后再评估（2026-12-31 审查结论）。
- xxnb0/deepseek-chan-fanpack：鲸鱼娘可移植人格、Skill 脚本与 16 方向宠物图集角色资料包（`assets/pets/chatgpt/` 新生成图集清晰标注 CC BY-NC-SA 4.0），但仓库根目录缺少覆盖脚本与文本的 `LICENSE` 文件，且常用表情库中 17 张原图属网络二创收集、`NOTICE.md` 自述未为整套素材设置统一许可，待补齐脚本许可与素材清单逐项授权后再评估（2026-12-31 审查结论）。
- anka-afk/blue-fat-fish-meme-pack：适配 Meme Manager 的 157 个「蓝色大肥鱼」分类 GIF 表情包索引库，但仓库根目录 `LICENSE` 仅为 Content Notice（非开源或 CC 许可），明确说明全部原图作者署名、原始出处与许可均未提供且待补充，待补齐原作者授权与规范许可后再评估（2026-12-31 审查结论）。

## 6. 既有约定

- 收录范围于 2026-11-06 放宽至任意合法平台，分类「B 站生活与内容理解」相应更名为「平台生活与内容理解」。
- 本清单是策展清单，不满足 awesome-dsh-plugin 的插件收录条件（需 `dsh.bundle` 清单与 `dsh-plugin` 话题）；那条路线属于未来的插件类项目，清单自身走「榜上榜」（已收录于 awesome-deepseek-harness）。
