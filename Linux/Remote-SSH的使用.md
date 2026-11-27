---
title: "Remote-SSH 的使用"
date: "2026-04-29T20:54:24+08:00"
tags:
  - Linux
  - SSH
  - VS Code
description: "记录通过 VS Code Remote-SSH 连接 Linux 云主机的远程开发流程，并补充服务器内存不足时配置 Swap 的步骤和重启后保持生效的方法。"
---

这篇笔记记录如何使用 Remote-SSH 在 Linux 云主机上进行远程开发。

连接前先确认服务器侧已满足：sshd 正常运行、22 端口监听、云安全组/防火墙放行 22。

```bash
systemctl status sshd
ss -tunlp | grep :22
```

# 打通远程开发环境（VS Code SSH）

1. **安装插件**：在 VS Code 插件市场搜索并安装 `Remote - SSH`。
2. **配置连接**：点击左下角远程连接图标（`><`），选择 `Connect to Host...` -> `Configure SSH Hosts`。

配置文件填入：

```text
Host ECS_Name
    HostName your_ecs_ip
    User your_user
    IdentityFile C:\Users\<用户名>\.ssh\id_ed25519
```

**注意（如果遇到访问问题）**：Windows 下的私钥权限需要收紧，才能正常使用 Remote-SSH。

1. 找到上一步 `IdentityFile` 指向的私钥文件，例如 `C:\Users\<用户名>\.ssh\id_ed25519`；如果私钥放在别处，以你的配置为准。
2. 右键点击文件 -> **属性** -> **安全** 选项卡 -> 点击下方的 **高级**。
3. **禁用继承**：点击“禁用继承”按钮，在弹窗中选择“将已继承的权限转换为此对象的显式权限”。
4. **清理用户**：在用户列表中，**删除**除你本人（你的 Windows 用户名）和 `SYSTEM` 以外的所有条目（特别是要把 `Authenticated Users`、`Users` 之类的全部移除）。
5. **确认权限**：确保你本人的权限是“完全控制”或“读取”。
6. 点击确定，再次尝试 VS Code 连接。

修改前可以用 `icacls <私钥路径> /save acl.txt` 记录原权限；如需回滚，在“属性 -> 安全 -> 高级”中重新启用继承。

# 配置虚拟内存（Swap，可选）

对于小型服务器，在编译 Go 项目或运行多个 Docker 容器时容易触发 OOM（Out of Memory），导致进程崩溃。配置 2G Swap 可以降低内存不足时进程被 OOM 杀死的风险，但会带来磁盘换页开销。

**配置方法：**

```bash
# 在根目录下预留一个 2GB 大小的文件
# fallocate 不像 dd 命令那样通过写入零来创建文件，而是直接在文件系统中分配磁盘块，速度极快。
sudo fallocate -l 2G /swapfile
# 设置权限，只允许 root 用户读写。
sudo chmod 600 /swapfile
# 把这个普通的 2GB 文件格式化为交换分区格式。
sudo mkswap /swapfile
# 正式挂载启用
sudo swapon /swapfile
# 将挂载信息写入系统启动表。
# 如果不执行这一步，服务器重启后 Swap 会失效。
# 先备份 fstab，避免写错导致开机失败。
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

如果 `swapon` 报 `Invalid argument`（常见于 XFS），改用 `dd` 重新生成：

```bash
sudo swapoff /swapfile
sudo rm /swapfile
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

验证：

```bash
sudo swapon --show
free -h
```

`/etc/fstab` 写错可能导致开机进入 emergency mode；确认 `mount -a` 或 `swapon -a` 无报错后再重启。如果重复执行过 `tee -a`，先删除重复行。
