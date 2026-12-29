[LW Tools](../README.md) / 使用指南

# 安装与部署

LW Tools 在运行程序的机器上启动服务，管理页面用浏览器打开。先看[更新日志](../CHANGELOG.md)，再按下表核对系统和芯片，或到[对应版本的 Releases 页面](https://github.com/AnxiangLemon/lw-tools-hub/releases/tag/v0.3.10)选择附件。请通过 [Telegram 联系人 @Mecury0701](https://t.me/Mecury0701) 咨询获取与授权。程序文件名中的 `<版本>` 表示实际版本号。

## 按系统和芯片选包

以下是 0.3.10 的构建目标。文件名包含系统和架构，例如 `lw-tools-0.3.10-windows-x64.zip`。Windows 使用 ZIP，Linux 和 macOS 使用 tar.gz。以实际取得的版本和配套说明为准。

| 系统 | 你的设备或运行环境 | 下载 v0.3.10 |
| --- | --- | --- |
| Windows | Intel 或 AMD，64 位 Windows | [`windows-x64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-windows-x64.zip) |
| Windows | ARM64 Windows | [`windows-arm64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-windows-arm64.zip) |
| Windows | 32 位 x86 Windows | [`windows-x86`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-windows-x86.zip) |
| Linux | x86_64 / amd64 | [`linux-x64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-linux-x64.tar.gz) |
| Linux | aarch64 / arm64 | [`linux-arm64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-linux-arm64.tar.gz) |
| Linux | ARMv7，32 位硬浮点系统（armhf） | [`linux-armv7`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-linux-armv7.tar.gz) |
| macOS | Apple 芯片，如 M 系列 | [`macos-arm64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-macos-arm64.tar.gz) |
| macOS | Intel Mac | [`macos-x64`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-macos-x64.tar.gz) |
| macOS | 两种 Mac 共用一份程序 | [`macos-universal`](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/lw-tools-0.3.10-macos-universal.tar.gz) |

Windows 在「设置 → 系统 → 系统信息」查看系统类型。Mac 可在「关于本机」确认芯片。Linux 可用 `uname -m` 查看架构，并用 `getconf LONG_BIT` 核对用户空间位数。即使设备装有 64 位 ARM 芯片，32 位系统也应按实际用户空间选择。

下载同版的 [SHA256SUMS.txt](https://github.com/AnxiangLemon/lw-tools-hub/releases/download/v0.3.10/SHA256SUMS.txt)，解压前请比对所选压缩包的 SHA-256。Windows 用 PowerShell 的 `Get-FileHash`，Linux 用 `sha256sum`，macOS 用 `shasum -a 256`，命令后跟压缩包文件名。摘要不一致时请停止操作并重新获取文件。

> 首次安装请将压缩包完整解压到单独的可写目录。已有数据时先[停机备份](backup.md)，再让新版沿用原数据目录。每个版本的解压目录相互独立，直接运行新目录里的程序可能看到空白工作台。

## Windows

将 `LW Tools <版本>.exe` 放在只有受信任用户可访问的可写文件夹中，双击运行。控制台出现「服务就绪」后，按[快速上手](quick-start.md)登录。关闭控制台会停止服务。

x64 和 x86 版使用 `VCRUNTIME140.dll`。如果系统提示缺少这个文件，请安装与程序架构一致的 Microsoft Visual C++ 运行库。ARM64 版采用静态链接的 C 运行库。

如果想把程序和数据分开存放，可在程序所在目录打开 PowerShell。以下示例将数据保存到当前用户的 `LWToolsData` 文件夹。先把文件名改为实际名称。

```powershell
& ".\LW Tools <版本>.exe" --data-dir "$HOME\LWToolsData"
```

以后请沿用同样的启动参数。直接双击程序会使用默认数据目录，除非已设置环境变量 `LWCLI_DATA_DIR`。

## macOS

Mac 版是终端程序，管理页在浏览器中打开。0.3.10 的最低部署目标设为 macOS 11.0。本版尚未经过 Mac 真机验证，采用本地临时签名，未做 Apple Developer ID 签名或公证。若系统阻止运行，请先联系提供方核实来源并获取符合设备安全要求的版本。

解压后在包含 `lw-tools` 的文件夹打开终端，依次运行以下命令。

```sh
./lw-tools --version
./lw-tools
```

核对版本后，保持终端窗口打开。用浏览器访问终端显示的管理地址，按[快速上手](quick-start.md)第 2 步完成登录。按 `Ctrl+C` 正常退出。若需要单独存放数据，可使用 `./lw-tools --data-dir "$HOME/LWToolsData"`，之后每次启动沿用该参数。

## Linux

### 在终端启动

0.3.10 的 Linux 构建面向 glibc 系统，依赖 OpenSSL 3 的 `libssl.so.3` 和 `libcrypto.so.3`。这三个架构的程序都引用了 glibc 2.39 的符号，并需要 `libgcc_s.so.1`。可用 `getconf GNU_LIBC_VERSION` 检查本机版本。请勿直接用于只有 musl 的环境。

使用普通用户进入解压后包含 `lw-tools` 的目录，执行以下命令。

```sh
chmod u+x ./lw-tools
./lw-tools
```

默认管理地址为 `http://127.0.0.1:17890`，数据保存在程序所在目录。按 `Ctrl+C` 可正常停止。使用下面的 systemd 配置时，请先退出前台实例。

### 用 systemd 持续运行

以下示例适用于首次部署。请先准备专用的非特权系统用户 `lwtools`，将程序放到 `/opt/lw-tools/lw-tools`，保证该用户可访问目录并执行程序。systemd 会为服务创建数据目录 `/var/lib/lw-tools`。若已在终端运行并产生了要保留的数据，请先按[备份与迁移](backup.md)迁入该目录，并确认 `lwtools` 有读写权限。

将以下内容保存为 `/etc/systemd/system/lw-tools.service`。

```ini
[Unit]
Description=LW Tools
Wants=network-online.target
After=network-online.target

[Service]
User=lwtools
WorkingDirectory=/opt/lw-tools
StateDirectory=lw-tools
StateDirectoryMode=0700
UMask=0077
ExecStart=/opt/lw-tools/lw-tools --data-dir /var/lib/lw-tools
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

加载配置，启动服务并检查状态。

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now lw-tools.service
sudo systemctl status lw-tools.service
```

看到 `active (running)` 后，在服务器上用有权限的账户查看 `/var/lib/lw-tools/config/lwcli.toml` 中的管理页访问令牌。要停机备份时，先按[备份指南](backup.md)核对发送任务，再执行 `sudo systemctl stop lw-tools.service`。完成后执行 `sudo systemctl start lw-tools.service`。

## 从自己的电脑访问服务器

默认设置只允许本机访问。若你可以通过 SSH 登录服务器，在自己的电脑上运行以下命令，将 `user@server` 替换为实际的 SSH 登录目标。

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:17890:127.0.0.1:17890 user@server
```

确认 SSH 连接成功且保持运行，再在电脑浏览器打开 `http://127.0.0.1:17890`。粘贴访问令牌前，核对 SSH 的目标服务器，以及浏览器地址栏中的本机地址和转发端口。无需将管理端口开放到公网。

> 如果 SSH 报端口占用、转发失败或连接已断开，请勿向当前页面输入令牌。这个地址可能指向本机的其他服务。本机模式会检查端口，若有冲突，请将服务端监听端口、隧道两端的端口和浏览器地址中的端口一起改为同一个空闲端口，再重新连接。

## 常用设置

| 用途 | 设置方式 |
| --- | --- |
| 指定数据目录 | 按 `--data-dir`、环境变量 `LWCLI_DATA_DIR`、程序所在目录的顺序选取。一个目录同一时间只能由一个实例使用。 |
| 临时调整监听 | 启动时传入 `--host 127.0.0.1 --port 17891`，仅对本次运行生效。 |
| 长期调整监听 | 停止服务，修改数据目录下 `config/lwcli.toml` 的 `[web]` 中的 `host` 和 `port`，保留原有 `token`，然后启动服务。 |
| 查看运行日志 | 查看数据目录下的 `logs/`，或在启动时加 `--verbose` 同步输出到终端。 |

> 将 `host` 设为 `0.0.0.0` 会监听所有 IPv4 网卡。确需局域网访问时，请先限制可连接的设备和网络范围。管理页访问方式与微信登录时的同网验证是两项独立设置，详见[账号管理](accounts.md)。
