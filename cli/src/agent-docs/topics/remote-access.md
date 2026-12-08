# 远程访问

Magnitude 在运行它的计算机的 10100 端口上提供推理 API。默认只有该计算机能访问。

## 基础 URL

- 兼容 OpenAI：`http://ADDRESS:10100/inference/v1`
- 兼容 Anthropic：`http://ADDRESS:10100/inference/anthropic`

在同一台计算机上，`ADDRESS` 为 `127.0.0.1`，无需 API 密钥。如果客户端要求提供密钥，填入任意值即可。

## 从其他设备访问

在 Magnitude 设置中启用网络访问，或在服务器配置文件 `~/.magnitude/config.json`（Windows 上为 `%USERPROFILE%\.magnitude\config.json`）中设置 `network.enabled`、`network.bind` 和 `network.apiKey`：

```json
{
  "network": {
    "enabled": true,
    "bind": "100.64.1.5",
    "apiKey": "A_LONG_RANDOM_KEY"
  }
}
```

`bind` 填写分配给服务器的 IP 地址，或省略以监听所有网络接口。使用长随机生成的密钥。更改后重启 Magnitude。该地址可以位于局域网或私有网络（如 Tailscale）。以 `Authorization: Bearer KEY` 或 `x-api-key: KEY` 发送密钥。在原生安装中，网络访问仅暴露推理端点（`/inference/v1` 和 `/inference/anthropic`）；浏览器应用和 `/rpc` 仍仅限回环访问（通过 SSH 隧道远程打开应用）。在 Docker 容器中，网络密钥也可用于登录容器内 `:10100` 上的浏览器应用。

检查连接：

```sh
curl -H "Authorization: Bearer KEY" http://ADDRESS:10100/inference/v1/models
```

| 响应 | 含义 |
| --- | --- |
| 连接被拒绝 | 网络访问已关闭，或所选地址不包含此网络。 |
| 401 | API 密钥缺失或已更改。 |
| 421 | 主机名不被接受。请使用 IP 地址，或由用户将该名称添加到该配置文件中的 `network.allowedHosts`。 |

## 远程推理服务器

在远程计算机上，仅安装 CLI（参见 `magnitude docs headless`），按上述方式在其 `~/.magnitude/config.json` 中启用网络访问，然后运行 `magnitude serve`。要在注销后及重启后保持服务运行，请将其设置为开机自启的后台服务，详见 `magnitude docs headless`；操作前请先征得用户同意。远程计算机上的 `magnitude status` 会显示其他设备可用的地址，但绝不显示密钥。

如果没有后台服务，请保持运行 `magnitude serve` 的终端打开。使用另一个 SSH 会话执行 `magnitude models list` 和 `magnitude models load <model-id>` 等命令。Ctrl+C 可停止。当该计算机上的桌面应用打开时，由应用提供服务，`serve` 会等待应用退出。

如需直接访问，启用网络访问并在客户端中使用服务器地址和 API 密钥。如需在不启用网络访问的情况下通过 SSH 连接，请在本机打开隧道：

```sh
ssh -N -L 10101:127.0.0.1:10100 user@server
```

保持隧道运行，本地使用 `http://127.0.0.1:10101/inference/v1`。通过此回环隧道无需 Magnitude API 密钥。模型管理命令仍在远程计算机上运行。

## 由旧版本设置的 Linux 服务器

由早期版本 Magnitude 设置为系统服务的 Linux 服务器在更新后仍可正常工作：它仍以 `magnitude.service` 在 `magnitude` 账户下运行，地址、端口和密钥不变。其数据和配置位于 `/var/lib/magnitude/.magnitude/`，因此配置文件为 `/var/lib/magnitude/.magnitude/config.json`。日志：`journalctl -u magnitude`。其他账户无法使用 `magnitude` 命令使用或控制该服务：`magnitude status` 会将其报告为其他账户的服务。

## 服务器上的更新

仅安装 CLI 的版本会在 `serve` 运行期间、请求之间自行更新，客户端会在恢复后重新连接。参见 `magnitude docs headless`。

## WSL

在 Windows 上的 WSL 中，`127.0.0.1` 指 Linux 发行版，而非 Windows。使用 WSL 镜像网络时，`http://127.0.0.1:10100` 可用。否则请使用 `ip route show default | awk '{print $3}'` 得到的 Windows 主机地址，并启用网络访问和 API 密钥。

## Docker

`magnitudedev/magnitude` 镜像运行 `magnitude serve`，始终在所有网络接口上接受带 API 密钥的连接。`MAGNITUDE_NETWORK_KEY` 设置密钥，`MAGNITUDE_ALLOWED_HOSTS` 添加主机名（逗号分隔）。使用容器在其宿主机上发布的端口，例如 `http://HOST:10100`，而非容器自身的 `127.0.0.1`。在容器内运行命令：`docker exec <container> magnitude ...`。