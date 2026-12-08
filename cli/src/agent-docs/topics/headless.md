# 无头使用

在没有桌面应用的情况下运行 Magnitude：在服务器上、通过 SSH，或为这台电脑上的其他应用提供服务。

## 安装

Magnitude 有两种安装方式：

- **桌面应用**，适用于有人使用该应用的笔记本电脑或台式机。它包含 CLI。可从 https://magnitude.dev/download 下载，或在终端中安装：

  ```sh
  curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop
  ```

  ```powershell
  & ([scriptblock]::Create((irm https://magnitude.dev/install.ps1))) -Desktop
  ```

- **仅 CLI**，适用于服务器或任何没有桌面应用的机器：

  ```sh
  curl -fsSL https://magnitude.dev/install.sh | sh
  ```

  ```powershell
  irm https://magnitude.dev/install.ps1 | iex
  ```

仅 CLI 安装不需要 root 或管理员权限。在 macOS 和 Linux 上，它安装到 `~/.magnitude/cli/<version>/`，并将 `magnitude` 命令放在 `~/.magnitude/bin/magnitude`，同时在 shell 启动文件中将 `~/.magnitude/bin` 添加到 PATH；打开新 shell 即可使用。在 Windows 上，它安装到 `%USERPROFILE%\.magnitude\cli\<version>\`，命令为 `%LOCALAPPDATA%\Programs\Magnitude CLI\magnitude.exe`，并添加到用户 PATH。

如果已安装桌面应用，仅 CLI 安装程序会提示这一点且不做任何更改：应用已包含 CLI。

## 提供服务

```sh
magnitude serve
```

`magnitude serve` 在前台运行 Magnitude 服务，直到按 Ctrl+C。它在 `http://127.0.0.1:10100` 上提供推理 API 和 Magnitude 应用，因此默认只有本机可以访问：

- OpenAI 兼容：`http://127.0.0.1:10100/inference/v1`
- Anthropic 兼容：`http://127.0.0.1:10100/inference/anthropic`

服务运行期间，`magnitude app open` 会在本机浏览器中打开 `http://127.0.0.1:10100` 上的 Magnitude 应用，或在没有浏览器的地方打印该地址。它与桌面应用是同一个应用，只是 Connections 中没有一键 Connect。

已加载的模型在一小时无请求后卸载，或在系统内存不足时卸载；下一次请求或 `magnitude models load` 会重新加载它。

在另一个 shell 中运行其他命令，例如 `magnitude status`、`magnitude models recommend` 和 `magnitude models pull <model-id>`。它们使用正在运行的服务，绝不会启动新服务。

要从其他设备访问，请在 `~/.magnitude/config.json`（Windows 上为 `%USERPROFILE%\.magnitude\config.json`）中设置 `network.enabled`、`network.bind` 和 `network.apiKey`，然后重启 `serve`。有关这些设置、SSH 隧道替代方案和故障排除，请参阅 `magnitude docs remote-access`。

### 桌面应用接管

一台电脑上只有一个 Magnitude 提供服务，且桌面应用始终优先。桌面应用打开时，由它提供服务，任何 `magnitude serve`（无论在终端还是后台服务中、无论在哪个账户下）都会打印另一个 Magnitude 应用正在提供服务并等待。应用退出后，`serve` 会自动重新接管。

## 在后台运行

设置前请先询问用户。后台服务会保持推理 API 运行，并在模型加载时占用内存和 GPU，直到被移除。

以下每个定义都会在启动时以无人登录状态启动 `serve`，并以该用户身份及其 `~/.magnitude` 运行。每个定义都调用 `magnitude` 命令（`~/.magnitude/bin/magnitude`，Windows 上为 `%LOCALAPPDATA%\Programs\Magnitude CLI\magnitude.exe`），绝不使用 `~/.magnitude/cli/<version>/` 内的路径。这样它能在更新后继续工作，并且在 macOS 和 Windows 上，之后安装桌面应用会通过同一定义运行应用的 CLI（Linux 上见切换到桌面应用）。桌面应用打开时无需更改任何内容：服务在应用提供服务时等待，在应用退出后恢复。

每台电脑只设置其中一种。用 `magnitude status` 检查它是否在提供服务。

### macOS

LaunchDaemon 通过 `UserName` 以该用户身份运行 `serve`。launchd 不会展开 plist 中的 `~` 或 `$HOME`，因此下面的 heredoc 写入绝对主目录路径。它需要 `sudo`；请以该用户身份运行命令，而不是在 root shell 中运行，以便 `$HOME` 和 `id -un` 指向该用户：

```sh
mkdir -p ~/.magnitude/logs
sudo tee /Library/LaunchDaemons/dev.magnitude.serve.plist > /dev/null <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>dev.magnitude.serve</string>
  <key>ProgramArguments</key>
  <array><string>$HOME/.magnitude/bin/magnitude</string><string>serve</string></array>
  <key>UserName</key><string>$(id -un)</string>
  <key>EnvironmentVariables</key>
  <dict>
    <key>HOME</key><string>$HOME</string>
    <key>PATH</key><string>/usr/bin:/bin:/usr/sbin:/sbin</string>
  </dict>
  <key>WorkingDirectory</key><string>$HOME</string>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>ProcessType</key><string>Interactive</string>
  <key>StandardOutPath</key><string>$HOME/.magnitude/logs/serve.log</string>
  <key>StandardErrorPath</key><string>$HOME/.magnitude/logs/serve.log</string>
</dict>
</plist>
EOF
sudo chown root:wheel /Library/LaunchDaemons/dev.magnitude.serve.plist
sudo chmod 644 /Library/LaunchDaemons/dev.magnitude.serve.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/dev.magnitude.serve.plist
```

启用 FileVault 时，重启后直到有人解锁磁盘才会启动任何内容。编辑 plist 后，运行下面的 `bootout` 命令，然后再次 `bootstrap`。

- 重启：`sudo launchctl kickstart -k system/dev.magnitude.serve`
- 日志：`~/.magnitude/logs/serve.log`，以及服务自身的日志 `~/.magnitude/logs/service.log`
- 停止并移除：

  ```sh
  sudo launchctl bootout system/dev.magnitude.serve
  sudo rm /Library/LaunchDaemons/dev.magnitude.serve.plist
  ```

由早期版本 Magnitude 设置为服务器的 Mac 有一个 `dev.magnitude.server` LaunchDaemon。它仍可工作。要移除它：`sudo launchctl bootout system/dev.magnitude.server && sudo rm /Library/LaunchDaemons/dev.magnitude.server.plist`。

### Linux

systemd 用户单元以该用户身份运行 `serve`，linger 会在启动时启动它，并在无人登录时保持运行：

```sh
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/magnitude.service <<'EOF'
[Unit]
Description=Magnitude

[Service]
ExecStart=%h/.magnitude/bin/magnitude serve
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
EOF
sudo loginctl enable-linger $USER
systemctl --user daemon-reload && systemctl --user enable --now magnitude
```

- 状态：`systemctl --user status magnitude`
- 日志：`journalctl --user -u magnitude`
- 重启：`systemctl --user restart magnitude`
- 停止并移除：

  ```sh
  systemctl --user disable --now magnitude
  rm ~/.config/systemd/user/magnitude.service
  systemctl --user daemon-reload
  ```

  如果 linger 仅为此开启，`sudo loginctl disable-linger $USER`。

通过 SSH 时，`systemctl --user` 需要用户的会话总线。如果报告无法连接，请直接以该用户身份通过 SSH 登录（不要通过 `su` 或 `sudo -u`）。

### Windows

计划任务以安装 Magnitude 的账户运行 `serve`。从管理员 PowerShell 中，将 `$account` 设为该账户（`COMPUTERNAME\user` 或 `DOMAIN\user`），将 `$userProfile` 设为其配置文件文件夹：

```powershell
$account = "$env:COMPUTERNAME\alice"
$userProfile = "C:\Users\alice"
# A task that runs before sign-in logs on as a batch job; Performance Log Users holds that right by default.
Add-LocalGroupMember -Group "Performance Log Users" -Member $account -ErrorAction SilentlyContinue
$action = New-ScheduledTaskAction -Execute "$userProfile\AppData\Local\Programs\Magnitude CLI\magnitude.exe" -Argument "serve"
$trigger = New-ScheduledTaskTrigger -AtStartup
# Checks every minute and starts serve again if it has exited; a running serve is left alone.
$restart = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 1)
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
$password = (Get-Credential $account).GetNetworkCredential().Password
Register-ScheduledTask -TaskName "Magnitude" -Action $action -Trigger $trigger, $restart -Settings $settings -User $account -Password $password -RunLevel Limited
Start-ScheduledTask -TaskName "Magnitude"
```

该任务保存账户密码（在提示中输入，而非在命令行中键入），因为 Windows 只有在无人登录时使用其密码才能运行任务。标准账户还需要以批处理作业登录的权限；上面的组会授予该权限（或在本地安全策略中授予"以批处理作业登录"）。账户密码更改后，请重新注册任务。

如果其他电脑需要访问它，请从管理员 PowerShell 在 Windows Defender 防火墙中允许入站 TCP 端口 10100。云服务器通常使用公用网络配置文件，因此该规则覆盖所有配置文件；将 `-RemoteAddress` 设为客户端的地址以仅允许它们：

```powershell
New-NetFirewallRule -DisplayName "Magnitude" -Direction Inbound -Protocol TCP -LocalPort 10100 -Action Allow -Profile Any -RemoteAddress Any
```

- 状态：`Get-ScheduledTask -TaskName "Magnitude" | Get-ScheduledTaskInfo`，以及 `magnitude status`
- 日志：`%USERPROFILE%\.magnitude\logs\service.log`
- 暂时停止：`Disable-ScheduledTask -TaskName "Magnitude"`，然后 `Stop-ScheduledTask -TaskName "Magnitude"`；`Enable-ScheduledTask -TaskName "Magnitude"` 会重新启用。
- 停止并移除，从管理员 PowerShell：

  ```powershell
  Stop-ScheduledTask -TaskName "Magnitude"
  Unregister-ScheduledTask -TaskName "Magnitude" -Confirm:$false
  ```

## 更新

仅 CLI 安装在 `magnitude serve` 运行期间自行更新。它在后台下载新发布版本，等待没有推理请求运行，将其安装到当前版本旁边，并就地重启。客户端在恢复后重新连接，后台服务在更新期间持续运行。如果新版本失败，它会被暂缓，当前版本继续提供服务。

要在停留在发布通道的同时停止自动下载，请在 `~/.magnitude/config.json` 中设置 `"autoDownloadUpdates": false`。`serve` 随后只打印有可用更新。按需安装：

```sh
magnitude update install
```

要固定特定版本（暂停自动下载、空闲安装和更新通知），请使用 `--version <semver>`（Windows 上为 `-Version <semver>`）安装，运行 `magnitude update install <semver>` 或 `magnitude update pin`，或在 `~/.magnitude/config.json` 中设置 `"pinnedVersion": "<semver>"`。运行 `magnitude update unpin`（或清除 `pinnedVersion`）以恢复正常的通道更新。

没有运行中的 `serve` 时，不会自行更新；`magnitude update install [version]` 仍然有效。

## 切换到桌面应用

从 https://magnitude.dev/download 安装桌面应用，或使用 `--desktop`（Windows 上为 `-Desktop`）重新运行安装程序，如上面的安装部分所示。应用会替换仅 CLI 安装：它移除 `~/.magnitude/cli`，其 CLI 成为 `magnitude` 命令。模型、设置和网络访问保持不变，因为两者都使用 `~/.magnitude`。上面设置的后台服务在所有操作系统上继续工作：它调用 `magnitude` 命令（现在是应用的 CLI），并在应用打开时等待。

在 Linux 上，桌面包提供 `/usr/bin/magnitude`。使用 `--desktop` 时，安装程序会立即将 `~/.magnitude/bin/magnitude` 指向它。使用下载的包时，仅 CLI 副本会继续运行，直到首次打开应用；然后 `~/.magnitude/bin/magnitude` 指向 `/usr/bin/magnitude`。

## 移除仅 CLI 安装

1. 使用上面针对该服务的移除命令，停止并移除任何后台服务。
2. 删除安装和命令。

   macOS 和 Linux：

   ```sh
   rm -rf ~/.magnitude/cli ~/.magnitude/bin/magnitude && rmdir ~/.magnitude/bin 2>/dev/null
   for f in "${ZDOTDIR:-$HOME}/.zprofile" "${ZDOTDIR:-$HOME}/.zshrc" ~/.bash_profile ~/.bash_login ~/.profile ~/.bashrc "${XDG_CONFIG_HOME:-$HOME/.config}/fish/config.fish"; do
     if [ -f "$f" ]; then sed -i.bak '/# >>> Magnitude CLI PATH >>>/,/# <<< Magnitude CLI PATH <<</d' "$f"; fi
   done
   ```

   该循环移除安装程序添加的 PATH 块（标记为 `# >>> Magnitude CLI PATH >>>`），并为每个更改的文件保留 `.bak` 副本。

   Windows PowerShell：

   ```powershell
   $dir = "$env:LOCALAPPDATA\Programs\Magnitude CLI"
   Remove-Item -Recurse -Force $dir, "$env:USERPROFILE\.magnitude\cli"
   # Edit the registry value directly so it keeps its type and unexpanded entries such as %USERPROFILE%.
   $key = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey("Environment", $true)
   $kind = $key.GetValueKind("Path")
   $path = $key.GetValue("Path", "", "DoNotExpandEnvironmentNames") -split ";" |
     Where-Object { $_ -and [Environment]::ExpandEnvironmentVariables($_).TrimEnd("\") -ne $dir }
   $key.SetValue("Path", ($path -join ";"), $kind)
   $key.Close()
   ```

3. 模型、设置、密钥和日志保留在 `~/.magnitude`（Windows 上为 `%USERPROFILE%\.magnitude`），以便之后的安装可以读取它们。仅在用户希望删除时才删除该文件夹。

已安装桌面应用时不要执行这些步骤：其卸载程序会移除它。