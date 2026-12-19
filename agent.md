# ScoreBeats Piano 维护指南

## 从哪里开始

这是一个无需构建的静态应用。界面、CSS、乐谱解析、音频、判定和 Canvas 绘制都在 [index.html](index.html)。用函数名定位代码，避免依赖行号。用户操作和键位见 [README.md](README.md)。

| 要改的功能 | 先看这些入口 |
| --- | --- |
| 启动与恢复 | `initApp` 恢复偏好和语言，打开 IndexedDB，加载曲库，再根据 `lastSong` 恢复选曲 |
| 选曲与搜索 | `loadLibraryCatalog` → `buildUnifiedSongList` → `renderSongLibraryModal`。点击曲目仍会触发隐藏的 `savedSongSelect` 的 `change` 事件 |
| 导入与分手练习 | `loadMidiBuffer` 按扩展名分派给 `parseStandardMidi`、`parseMusicXml` 或 `parseCompressedMxl`。保留原始 `rawNotes`、`rawPedals`，由 `applyTracksAndAssist` 等生成演奏数据 |
| 输入与判定 | Web MIDI、电脑键盘、屏幕琴键共用 `onNotePressed` 和 `onNoteReleased`，延音踏板走 `setSustainPedal`。调整判定时也要检查 `gameLoop` 中的超时失误 |
| 时间与绘制 | `gameLoop` 推进 `songTime`，`jumpToTime` 处理跳转和 A-B 循环。`draw` 按 `scoreViewSelect` 切换显示，小谱和横向谱共用 `drawStaff`。`getFallingBar`、`draw88Keyboard` 和 `getMidiAtCanvasPoint` 共用 `buildKeyboardLayout` 的键位 |
| 成绩与分享 | `showResult` 结算并按条件写入历史，`renderResult` 负责重绘。切换语言只重绘，不能重复记分。同步检查 `copyResultText` 和 `downloadResultImage` |

## 兼容性约束

- **语言**。默认简体中文，内部值为 `zh`，页面语言为 `zh-CN`。静态文案以中文为正文，配套 `data-en`、`data-ja`，提示用 `data-en-title`、`data-ja-title`。动态文案用 `tr(中文, 英文, 日文)`。检查 `applyLanguageUI`、Canvas、错误提示、帮助和成绩卡。导入文件名和音轨名用 `textContent` 显示。
- **曲目标识**。`currentFileName` 同时用于查找历史和单曲设置。教材曲使用 `__lib__` 加清单中的相对路径，导入曲使用文件名。示例曲用 `demos[].key` 选曲和收藏，用 `dbKey` 查成绩。显示名称用 `songTitleFor`。重命名文件或统一标识前要考虑旧记录迁移。
- **存储**。IndexedDB 的 `TaikoPianoMIDI_DB` 数据库中，`songs` 以 `name` 为主键，同名导入会覆盖。localStorage 中的 `PREFS_STORAGE_KEY`、`HISTORY_STORAGE_KEY`、`FAVORITES_STORAGE_KEY` 分别管理偏好、成绩和收藏。每曲只保留最近 30 次演奏明细。单曲调号用 `taiko_song_keysig_` 前缀，自动踏板用偏好对象里的 `autoPedal_` 前缀。本地与线上数据按来源隔离。
- **曲库与许可**。[midi/catalog.json](midi/catalog.json) 支持按 `prefix/pad/count` 展开或逐首写 `items`。当前有 4 套教材共 75 首，另有 3 首程序生成的示例曲。`midi/czerny100/` 中的 MXL 文件尚未列入清单。新增曲目要核对三语名称、文件路径和授权，单曲许可优先于分类许可。保留 [MIT 声明](LICENSE)，乐谱另按各自许可处理。

## 优先排查的优化点

以下是代码审查发现的风险，尚未修复。修改前先复现，性能优化先测量。

1. **通关统计不一致**。`showResult` 按能量达到 75% 判定通关，`buildUnifiedSongList` 却用 `Boolean(bestRank)` 统计。让一首新曲以低能量完成挑战，核对成绩页、曲库进度和“仅未通关”筛选。历史明细未保存通关标志，旧数据不能仅凭评级推断通关。
2. **跳转后踏板可能重复判失误**。`jumpToTime` 把所有踏板的 `onJudged` 设为 `false`，而 `gameLoop` 仍会检查已过去的踩下时间。开启踏板判定，跳到曲中或循环两次，观察失误数。分别覆盖已结束、跨越跳转点和尚未开始的踏板。
3. **长曲加载和播放开销**。`applyTracksAndAssist` 对每个音符调用 `deduped.find`，最坏为平方级。`gameLoop`、`draw` 和 `draw88Keyboard` 也会遍历音符。用同一长曲比较加载时间和帧耗时。若引入索引，保持同音高 50 ms 去重、同音最近匹配和等待模式的和弦判定，跳转及循环时重定位索引。
4. **存储失败不可见**。`saveAllPreferences` 和 `recordSongResult` 中存在空 `catch`。测试禁止存储或配额耗尽时的行为，让用户能区分本次演奏结果和已成功保存的记录。

## 验证与发布

在项目根目录运行以下命令，打开 <http://127.0.0.1:8000/>。直接用 `file://` 打开可能导致曲库请求失败。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

在浏览器中打开 [MIDI 分手测试](tests/midi-hands.html) 和 [落键测试](tests/falling-notes.html)，检查各项是否通过。按改动范围选择以下回归检查，涉及删除、覆盖和存储故障时使用临时浏览器配置。

- 首次打开显示中文。搜索“巴赫”应有 15 首。选第 2 首，切换中英日文，确认曲名、来源、CC BY-SA 3.0 许可和个人最佳一致。刷新后恢复上次选曲和语言。
- 试弹示例曲，导入 MIDI 和 MXL。检查单手练习、等待和弦、变速、A-B 循环及踏板。练习不写成绩，挑战完成只写一次。切换成绩页语言后检查历史条数、复制文本和 PNG。
- 在等待和弦时按下其中一个音，切换横向谱和落键，确认已按的音与得分保留，按齐后继续播放。刷新后应恢复上次选择的显示模式。
- 检查高低音谱号是否显示为方框。图形渲染依赖系统字体，当前优先使用 Noto Music、Segoe UI Symbol。实体 MIDI 连接和踏板需用真实设备单独验证。

独立仓库为 [jokergaming/scorebeats-piano](https://github.com/jokergaming/scorebeats-piano)。推送 `main` 会自动将仓库根目录发布到 [GitHub Pages](https://jokergaming.github.io/scorebeats-piano/)，根目录文档也可能公开。资源路径使用相对路径，避免丢失 `/scorebeats-piano/` 前缀。分享地址取自 `<link rel="canonical">`。发布后核对对应提交的 Pages 部署结果，并实际访问首页、`midi/catalog.json` 和一首教材曲。
