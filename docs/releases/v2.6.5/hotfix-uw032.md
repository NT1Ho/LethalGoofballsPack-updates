# LethalGoofballsPack V2.6.5 正式热更新记录

正式基线为 V2.6.5 万能扳手 0.2.31-dev 热更新（Pack Updater 1.18.1）。本次热更新包含 Universal Wrench 0.2.32-dev、Hatchet 0.2.86 及一次性配置迁移。V2.6.5 标签沿用，GitHub 与 COS 正式签名清单均已读回。

- 正式签名清单 payload SHA-256 为 bafe5bd61ffda25b9779eb9706cb4ba622e4d915f640c4e58df3961f1c5afde5。清单有 7 个替换项和一个配置迁移标记。旧 GitHub 与 COS 签名及 8 个热更新对象均已通过预检查。
- Pack Updater 1.18.2 源码 fd55ce9f632f5cf132281416048b4721d21590cc，开发分支 release/v2.6.5 已确认远端。EXE SHA-256 为 4cd160ebf4a2b7f00f3d104397a7fee61ebf075d155bd1a6eef8be165bb499e2。随包 F8 诊断与当前正式接收端的 DLL 校验值相同。
- 真实旧版隔离整合包通过签名预演。预演用本地候选内容，既有配置只改 [Aim HUD] 下的 Hit Feedback，从 HatchetOnly 迁移到 Global。再次检查为零文件变更，迁移后手动改回的设置保留。Off 保留、初次安装及跳过版本由 7 项自动化覆盖。接收端自更新的隔离测试另有 33 项通过。
- 旧接收端实际从 1.18.1 升级到 1.18.2，再从正式渠道安装全部 8 个文件。签名和逐个文件 SHA-256 校验通过。仅命中反馈一键迁移，夹具原有存档、F8 与其他配置按字节核对。后续检查零变更，手动改回的配置保留。发布前的正式签名、对象和回退包已留存。

手电电量从 37% 回到 100% 已由正式 0.2.31-dev 和 0.2.32-dev 实机对照确认。用户决定沿用既有电量行为。两个版本均走同一个原版丢弃、磁吸、起飞和存档流程。


| 最终产物 | 版本或完整校验值 |
| --- | --- |
| Universal Wrench 运行提交 | d579bd3f023120ecef5653c025a05ce314d84acb |
| Universal Wrench 实机验收提交 | fc0d5bed0599cda78f4ee978cfdee2fa7cccbf42 |
| Hatchet 运行提交 | 2de93c6421019b0bb9decdf4631588669c9f06e2 |
| Hatchet 实机验收提交 | f0e6d42eebe935eca6addcf31e3429db5d8729ce |
| Pack Updater 运行提交 | fd55ce9f632f5cf132281416048b4721d21590cc |
| 正式热更新 ZIP SHA-256 | d55bd9b6b4ab499962567a9bedad3f8958191063f36338ab06115a771e838562 |

- 实机房主与客机停车取物 120/120。旧版对照起飞仅 3/5，新版 5/5，连续三次存读无丢失或重复。一次收完 8 件后驾驶超过 100 米，两端均保留 8 件。真实地板落点行车收回后，双端确认可用原版界面再次取出。
- 机枪对敌的 48 次实际扣血与对队友的 10 次实际扣血均产生对应标记。双端手斧、铲子、刀与霰弹枪单目标实际命中各闪一次。具体回归及未验证边界见 Wrench 的《实机返修验收》。
- [整合包正式发布](https://github.com/NT1Ho/LethalGoofballsPack-updates/releases/tag/V2.6.5)
- [Pack Updater 1.18.2](https://github.com/NT1Ho/LethalGoofballsPack-updates/releases/tag/updater-v1.18.2)
