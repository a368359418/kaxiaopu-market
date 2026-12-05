# 发布参数与流程

- 仓库：`kaxiaopu-market`（卖家开店说明，公开仓）
- 内容许可：CC BY 4.0；无示例代码，不设代码许可
- 版本与逐文件 hash 见 `MANIFEST.json`（`contentHash` 为所有跟踪文件按路径排序后拼接的 sha256）
- 变更记录：本仓为产品说明，规则变更以产品页面与在线协议为准

## 镜像

- GitHub：https://github.com/a368359418/kaxiaopu-market
- Gitee：https://gitee.com/kaxiaopu/kaxiaopu-market

两个仓内容同源；以 GitHub 为主。Gitee 镜像若因平台限制更新滞后，以 GitHub 为准。

## 更新方式

改 `deploy/build_market_repo.py` 中对应文案 → 重跑生成 → 校验 `MANIFEST.json` → 分别推送 GitHub / Gitee。
文案必须来自卡小铺线上真实页面/配置；不得照抄参考项目的数字、承诺或主体信息。
