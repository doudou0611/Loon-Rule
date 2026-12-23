# Loon-Rule

[Galgame.list](Galgame.list) 用于将 Galgame 下载流量交给指定的机房策略。规则按域名匹配，同一主机上的网页和其他文件也会走该策略。

## 添加到 Loon

1. 复制订阅链接 `https://raw.githubusercontent.com/doudou0611/Loon-Rule/main/Galgame.list`。
2. 在 Loon 的「订阅规则」中添加 Raw 链接，策略选择只含机房节点的组。检查该组的故障转移选项，避免回落到家宽。
3. 将此订阅放在可能冲突的通用订阅前面。开启规则模式，新建下载并在请求记录中检查最终下载主机、命中规则和实际出口。

也可以把下面的配置合入现有的 [Remote Rule] 段。将「机房」换成设备已有的策略名。

```ini
[Remote Rule]
https://raw.githubusercontent.com/doudou0611/Loon-Rule/main/Galgame.list,policy=机房,enabled=true
```

## 更新

修改 Galgame.list 并推送到 main 后，各设备可沿用同一链接，在 Loon 中刷新订阅。若仍显示旧版，先检查 Raw 内容是否已更新。

- 新增下载节点时，优先用 DOMAIN 精确匹配跳转后的主机。仅在确认专用下载域名的子域会轮换时使用 DOMAIN-SUFFIX。
- TouchGal 匹配下载专用后缀。共享网盘仅匹配列出的主机，避免影响整个平台。未收录的中转或新节点会按其他规则处理。
- 规则文件不写策略名、文件名、完整下载链接或签名参数。

参考 [Loon 订阅规则](https://nsloon.app/docs/Rule/sub_rule/) 和 [官方示例配置](https://github.com/Loon0x00/LoonExampleConfig/blob/master/example.conf)。
