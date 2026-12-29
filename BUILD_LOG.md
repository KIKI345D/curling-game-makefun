# 制作记录 Build log

- 2026-12-29 上午：make.fun 每日检查发现冰壶单
  （best-curling-game-20261228-2125，$100 / 50 名），同日做出可玩原型，
  Parker 试玩确认「游戏可以」后补截图与仓库材料。未提交、未建公开仓库，
  等 Parker 确认最后一步。
- 设计：俯视冰道 + 营垒（house）、红队（玩家）对 AI 黄队、3 局、
  每局各 4 壶、后手（hammer）随得分方轮换；瞄准虚线预览弯曲轨迹、
  蓄力条、Q/E 旋转、按住空格刷冰（刷冰轨迹 + 粒子）、撞壶弹性碰撞、
  前掷线/丁字线/后线齐全，局数/后手/比分常驻 HUD。
- 物理校准：摩擦 0.986/帧，力度约 57% 正好滑到圆心；弯曲随减速增强、
  刷冰时弯曲降为 35%、摩擦降至 0.9945；AI 会打定点（draw）与清壶
  （takeout），带噪声。
- 游戏为单文件 `game/index.html`（约 15 KB），零网络请求、零外部库，
  离线双击即玩；含 `?demo=1` 演示场景（刷冰中局面）方便截图。
- 截图：`screenshots/` 三张 1280×900（瞄准蓄力 / 刷冰轨迹 / 营垒计分）。
  本机无可用桌面浏览器，这三张由 Node 执行游戏自身 canvas 绘制代码渲染
  预览；按规则「浏览器实拍、不得合成」，正式提交前应在真浏览器打开
  游戏（含 ?demo=1）重拍同名三张再提交。
- 仓库：`main.ts` 与 `vendor/makefun-game.ts` 取自官方 kit starter
  （kit.json sha256 已与站点核对一致，vendor 文件逐字节未改）；
  本地 `MAKEFUN_OUTPUT_DIR=out node main.ts` 已跑通，dossier.json 正常生成。
- 制作会话记录（transcripts）：提交时需用 kit CLI 打包 agent 会话
  （`node cli/makefun.mjs bundle`），与 repo_url + commit_sha 一起提交；
  领奖需 Solana 钱包，由 Parker 本人绑定。
