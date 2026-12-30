# loon

个人 Loon 插件与规则仓库。每个项目一个英文文件夹，同类合并、不同指向分开。

## 目录

| 文件夹 | 内容 | 订阅链接 |
|---|---|---|
| `bank/` | 银行保险防检测与直连优化（平安/建行/中信/农行/银联）+ 直连域名名单 | [bank-bypass.plugin](https://raw.githubusercontent.com/leesincool6/loon/main/bank/bank-bypass.plugin) / [direct.list](https://raw.githubusercontent.com/leesincool6/loon/main/bank/direct.list) |
| `bybit/` | Bybit 相关域名规则（备用，未订阅） | [bybit-rules.list](https://raw.githubusercontent.com/leesincool6/loon/main/bybit/bybit-rules.list) |
| `jtc/` | 捷停车：每日签到 / 浏览找优惠 / 浏览车位优选，微信小程序抓登录态，每天 08:30 自动执行 | [jtc.plugin](https://raw.githubusercontent.com/leesincool6/loon/main/jtc/jtc.plugin) |
| `moa/` | MOA 移动办公版本伪装（绕强制升级） | [moa-spoof.plugin](https://fastly.jsdelivr.net/gh/leesincool6/loon@main/moa/moa-spoof.plugin) |
| `muse/` | Muse（Meta AI）域名规则 | [muse.list](https://raw.githubusercontent.com/leesincool6/loon/main/muse/muse.list) |

## 维护约定

- 新项目单独建英文文件夹，插件和脚本放一起，插件里 script-path 指向同文件夹脚本
- 同类、同指向的名单合并放一个文件夹；不同 App、不同指向分开
- 改完 jsDelivr 链接的脚本记得 purge：`https://purge.jsdelivr.net/gh/leesincool6/loon@main/<路径>`
