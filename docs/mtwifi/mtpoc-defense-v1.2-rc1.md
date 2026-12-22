# MT7981 mt_wifi 7.6.7.3 · v1.2-rc1 防御与验收

2026-12-22 重新整理。四个候选补丁与原 RC1 相同，未写入设备，未发布。适用原生 AP 的 WPA2-PSK、WPA3-SAE 及过渡模式，WPS、802.1X 关闭。保留 v1.1 回滚镜像及配置。先检查所有 BSS 的配置，特别是访客网络。

**限制**　9007 会拒绝原生 AP 的合法 OWE 关联，且不修改信标。提供 Enhanced Open 或 OWE Transition 的 AP 不适用整包，不能将其降级成明文网络。9009 对同地址并发 SAE 认证采取保守拒绝，合法重认证可能出现重试。

## 版本与来源

- [目标分支快照](https://github.com/kaiwater/immortalwrt-mt798x-rebase/tree/0a55702f297b2a85b2284068d2b1e264d0180f30) 为 25.12-accept-v1.1。
- [厂商驱动补丁基线](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/tree/419ca3e139/package/mtk/drivers/mt_wifi/patches-7673) 加 [build 仓库发布补丁](https://github.com/kaiwater/immortalwrt-mt798x-build/tree/mtwifi-sae-accept-v1.1/patches/mt_wifi) 可重建相同的 mt_wifi Makefile 和 70 个基线补丁。没有对旧构建号 f6b7e92985 所有仓库文件做等价性证明。
- 源包 mt79xx_20250408-705eb4.tar.xz，SHA256 为 b029d7b43c498193092dc6a3c857361c8835ce34bb306561c550ac0539784a78。
- [SAEnguine](https://www.openwall.com/lists/oss-security/2026/12/12/5)、[PiSKuit](https://www.openwall.com/lists/oss-security/2026/12/18/6) 及[历史验证](https://github.com/kaiwater/immortalwrt-mt798x-build/blob/mtwifi-sae-accept-v1.1/docs/issues-public/2026-12-15-mtwifi-poc-analysis.md)。其他机型披露、既有 RC2 样本和本候选测试分别记录。

## 公开项目的防御矩阵

| 编号 | 保护措施 | 证据及边界 |
|---|---|---|
|01|044、9002 依据 WPS 配置执行 RSN 校验|既有样本未复现，逐 BSS 复核配置|
|02|043、044 限制密钥未就绪时启动握手|既有测试只证明前置拒绝|
|03|047、055、9001 绑定新 SAE 认证与代次|9009 加严，PMKSA 独立验收|
|04|原生端口控制与 041 接收端条目选择|核对授权前后业务状态|
|05|046 AP/STA 关联失败处理|9007 临时限制原生 AP OWE|
|06|045、043 EAPOL 角色与状态校验|既有测试未进入目标路径，保留待验证|
|07|054 PMF 会话保护|非 PMF 仍有限制|
|08|051 四地址学习|MAP/MWDS 不作承诺|
|09|053 统一 PMF 和 Action 分类|既有样本存在背景帧，返回帧语义待核实，9004 只限日志|
|10|9006 单一 AKM，9007 限制原生 AP OWE|选择逻辑已作主机测试，完整关联尚未验证|
|11|9009 新关联绑定 SAE 代次|不改变兄弟记录回收与缓存寿命|
|12|9008 跨 BSS 关联保留原会话|待同频、多 BSS、漫游实测|

## 评审要点

- 9006 在 PeerAssocReqCmmSanity 拒绝重复写入安全 IE 和过长 IE。WPACheckAKM 校验套件计数并单独计算 AKM 位图和 KDF，通过 BSS 校验后提交。保留 AP 混合广告和 FT、SHA256 别名。旧客户端、FT 调用和同时携带 WPA/RSN 的兼容性待测。
- 9007 在 APBuildAssociation 的原生 OWE 处理分支返回 MLME_INVALID_AKMP 并使用已有回滚。底层实现、STA/APCLI 与 hostapd 路径未修订。
- 9008 在解析及二次查表后检查目标与已绑定 BSS。关联和重关联目标不一致时丢弃，保留原条目。Authentication 与 SA Query 流程未改变。
- 9009 在 SAE 表锁内核对地址、非零代次、ACCEPTED、PMKID、时间及 PMK，拒绝活动兄弟实例的歧义状态。PMKSA 分支、计时器和其他表的锁序未变。

## 应用、验证、回退

在干净的目标分支快照上新建候选分支。以下方法仅选一种。git am 文件包含四份补丁及本说明，仓库级 patch 只添加四份补丁。脱钩构建可直接复制 patches-7673 内的四份文件至 build 仓库 patches/mt_wifi。嵌套 diff 请保留上下文空格。

~~~sh
BUNDLE=/absolute/path/mtwifi-v1.2-rc1
(cd "$BUNDLE" && sha256sum -c SHA256SUMS)
git switch -c 25.12-accept-v1.2-rc1 0a55702f297b2a85b2284068d2b1e264d0180f30
git am --whitespace=nowarn "$BUNDLE/mtwifi-v1.2-rc1-mail.patch"
~~~

若只取仓库级 patch，在未应用时先 git apply --check --whitespace=nowarn，再 git apply --whitespace=nowarn。未提交且未改动可用 git apply --reverse 回退。已提交使用 git revert 对应提交。实机需恢复对应机型的已知良好镜像。

~~~sh
make package/mtk/drivers/mt_wifi/clean V=s
make package/mtk/drivers/mt_wifi/prepare V=s
make package/mtk/drivers/mt_wifi/compile -j1 V=s
python3 "$BUNDLE/check-policy.py" /absolute/path/to/prepared-driver
~~~

prepared-driver 目录应包含 mt_wifi/embedded，只用可信源码。两套基线均通过 70+4 个补丁重放及反向还原。GNU patch 使用 fuzz=0，新增四个补丁无偏移。主机测试抽取 WPACheckAKM、sae_assoc_matches，用简化锁和类型，两组宏各 26 项通过。ASan/UBSan 开启，受 ptrace 限制关闭 LeakSanitizer。9007/9008 只查静态接入点。尚未完成 MT7981 交叉编译、内核并发、实机及专项安全验证。

先完成目标配置编译，再单机验证 WPA2、SAE、mixed、PMF、PMKSA 和正常重认证。分开记录 300 秒前后重连与实际缓存命中。核对原有客户端保持、同频多 BSS 和正常漫游、DHCP/DNS、reload 与重启，观察 24–48 小时。若合法客户端反复被拒、无关会话中断、内核异常或业务不可恢复，停止推广并回滚。
