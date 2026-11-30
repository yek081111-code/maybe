# 个人多国家 VPN 项目进度

> 最后更新：2026-11-30  
> 状态：准备阶段；尚未购买 VPS，尚未部署 VPN。

## 项目目标

搭建由自己管理的 VPN 服务，供手机和电脑使用；首阶段建立一个长期在线的新加坡出口节点，之后视需要增加美国、日本等节点。

## 已确定的技术路线

- VPN 协议：WireGuard
- 管理面板：wg-easy v15
- 部署方式：Docker Compose
- 服务器操作系统：Ubuntu 24.04 LTS
- 首个节点：新加坡（DigitalOcean SGP1 为当前候选）
- 客户端：Windows、macOS、iOS / Android
- 管理后台：不直接开放给整个公网；优先通过 SSH 隧道或受限访问管理
- 服务器目标：长期运行，配置自动重启与基本安全防护

## 已完成

- [x] 选定并检查上游项目：<https://github.com/wg-easy/wg-easy>
- [x] 查看官方 README 与 Docker Compose 示例，确认使用 ghcr.io/wg-easy/wg-easy:15
- [x] 在 Windows 本机生成 ED25519 SSH 密钥对
- [x] 确认公钥格式正确（公钥内容不在此文件中保存）
- [x] 初步确定首个节点地区为新加坡

## 尚未完成

- [ ] 最终核对 VPS 服务商、机房、价格与流量条款
- [ ] 创建 VPS（目前没有服务器实例）
- [ ] 将 SSH 公钥添加到 VPS
- [ ] 编写并审核 cloud-init / 初始化脚本
- [ ] 安装 Docker 与 wg-easy
- [ ] 配置防火墙、IPv4 转发、NAT、DNS 与自动重启
- [ ] 限制管理界面访问
- [ ] 创建手机和电脑客户端配置
- [ ] 验证出口 IP、DNS、IPv6、连接稳定性及重启后恢复

## 当前 VPS 候选配置（未购买）

DigitalOcean 新加坡 SGP1，Ubuntu 24.04，页面当时显示：
- 2 vCPU
- 2 GB RAM
- 60 GB SSD
- 3 TB 流量
- 约 US$18/月（以创建时控制台最终报价、税费和账户抵扣为准）

以上只是当前候选配置，不代表已下单或产生服务器费用。创建前应再次确认实际报价和资源规格。

## 安全约定

- 不把 SSH 私钥、私钥密码、登录密码、API Token、支付信息或 VPN 客户端私钥提交到仓库。
- SSH 私钥只保留在用户自己的 Windows 设备上。
- 服务器管理端口不应无必要地暴露到公网。
- 部署脚本应先审查再执行；不使用来源不明的一键脚本。
- 购买、创建收费资源及付款由用户本人确认。

## 下次继续时的第一步

先复核 DigitalOcean SGP1 的最终套餐与费用，并完成一份可审查的 cloud-init 初始化配置；在用户确认创建 VPS 前，不执行购买或创建操作。服务器创建后再 SSH 登录、部署并逐项验证 wg-easy。

## 上游项目

- wg-easy：<https://github.com/wg-easy/wg-easy>
- 官方文档：<https://wg-easy.github.io/wg-easy/latest/>
