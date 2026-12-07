# 🖥️ Docker Desktop Guide

> Windows 10/11 · macOS · Linux desktop — GUI, Docker Engine, Compose and more in one app
> **Platform:** developer workstations (not Windows Server)

---

## 📋 About Docker Desktop

Docker Desktop is a GUI application for developer machines. It bundles everything you need in one installer:

| Component | What it gives you |
|---|---|
| **Docker Engine** | The daemon that builds and runs containers (inside a lightweight VM on Windows/macOS) |
| **Docker CLI** | The `docker` command, available in any terminal |
| **Docker Compose** | `docker compose` V2 plugin, installed automatically |
| **Docker Buildx** | Advanced image builds (multi-platform) |
| **Dashboard (GUI)** | Manage containers, images, volumes and builds with a mouse |
| **Kubernetes** | Optional single-node cluster (enable in Settings) |
| **Extensions** | Add-on tools installed from inside the dashboard |

> ⚠️ **Docker Desktop is NOT supported on Windows Server.** Use Docker Engine via PowerShell instead — see [`README_WINDOWS.md`](./README_WINDOWS.md).

---

## 1. Docker Desktop vs Docker Engine

| | Docker Desktop | Docker Engine |
|---|---|---|
| Interface | GUI + CLI | CLI only |
| Best for | Development on PC / Mac | Servers & production |
| Windows Server | ❌ Not supported | ✅ Supported |
| Linux servers | Not intended | ✅ Recommended |
| Includes Compose | ✅ Automatically | Via `docker-compose-plugin` |
| Runs in a VM | Yes (WSL 2 / Hyper-V on Windows, a lightweight VM on macOS/Linux) | No (native on Linux) |
| Licence | Free for personal, education, open source and small business; paid for larger companies | Open source, free |

> 💼 **Licensing:** Docker Desktop is free for small businesses (fewer than 250 employees **and** less than $10 million annual revenue), personal use, education and non-commercial open source. Larger organizations need a paid subscription. Docker Engine itself is not affected. See Docker's [licence agreement](https://docs.docker.com/subscription/desktop-license/).

---

## 2. Install on Windows 10 / 11

### System requirements

- 64-bit Windows 10 or 11 (a version still within Microsoft's servicing timeline)
- **WSL 2** (recommended backend; works on Home, Pro, Enterprise, Education) **or** Hyper-V (Pro / Enterprise / Education only)
- Hardware virtualization enabled in BIOS/UEFI
- 64-bit CPU with Second Level Address Translation (SLAT) and at least 4 GB RAM (8 GB recommended)

> Windows containers need Windows Pro or Enterprise with the Hyper-V backend. Home edition runs Linux containers only.

### Steps

1. Enable WSL 2 (PowerShell **as Administrator**):

```powershell
wsl --install
wsl --update
wsl --set-default-version 2
wsl --version
```

2. Download the installer from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) and run **Docker Desktop Installer.exe**.
3. Keep **Use WSL 2 instead of Hyper-V** ticked, finish, then restart if asked.
4. Start **Docker Desktop** from the Start menu and accept the licence terms.
5. Wait until the whale icon in the system tray stops animating (status: *Engine running*).
6. Verify:

```powershell
docker version
docker run hello-world
docker compose version
```

### Silent / command-line install

```powershell
Start-Process 'Docker Desktop Installer.exe' -Wait -ArgumentList 'install','--quiet','--accept-license'
```

### Allow a non-admin user to use Docker (Hyper-V / Windows containers)

```powershell
net localgroup docker-users "<DOMAIN\username>" /add
```

---

## 3. Install on macOS

1. Download the correct build: **Apple silicon** (M-series) or **Intel chip**.
2. Open the `.dmg` and drag **Docker** into **Applications**.
3. Launch Docker from Applications and accept the licence.
4. Verify in Terminal:

```bash
docker version
docker run hello-world
```

Homebrew alternative:

```bash
brew install --cask docker
```

---

## 4. Install on Linux (desktop)

Docker Desktop for Linux is for developer workstations (Ubuntu, Debian, Fedora). Servers should use Docker Engine — see [`README_LINUX.md`](./README_LINUX.md).

```bash
# After downloading the .deb package from docker.com
sudo apt-get update
sudo apt-get install ./docker-desktop-<version>-<arch>.deb

# Start / enable Docker Desktop for your user
systemctl --user start docker-desktop
systemctl --user enable docker-desktop
```

---

## 5. Starting & Stopping Docker Desktop

| Platform | Start | Stop |
|---|---|---|
| Windows (GUI) | Start menu → *Docker Desktop* | Tray whale icon → **Quit Docker Desktop** |
| Windows (PowerShell) | `Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"` | `Stop-Process -Name "Docker Desktop"` |
| Windows (CMD) | `start "" "C:\Program Files\Docker\Docker\Docker Desktop.exe"` | `taskkill /IM "Docker Desktop.exe" /F` |
| macOS | `open -a Docker` | `osascript -e 'quit app "Docker"'` |
| Linux | `systemctl --user start docker-desktop` | `systemctl --user stop docker-desktop` |

Newer Docker Desktop releases also include a CLI for the app itself:

```bash
docker desktop start      # Start Docker Desktop
docker desktop stop       # Stop Docker Desktop
docker desktop restart    # Restart Docker Desktop
docker desktop status     # Show whether it is running
docker desktop version    # Show Docker Desktop version
```

> 💡 Check `docker desktop --help` on your installed version — available sub-commands depend on the release.

---

## 6. The Dashboard (GUI) at a glance

| Area | What you do there |
|---|---|
| **Containers** | Start / stop / restart / delete, open logs, open a terminal (Exec), inspect files, view stats, open mapped ports in the browser |
| **Images** | Pull, run, push, delete and inspect local images; vulnerability summary via Docker Scout |
| **Volumes** | See and clean up persistent data; browse volume contents |
| **Builds** | Build history and build logs |
| **Extensions** | Browse and install add-ons |
| **Settings (⚙️)** | General, Resources, Docker Engine, Kubernetes, Network, Features in development |
| **Whale tray icon** | Quick status, **Settings**, **Troubleshoot**, **Restart**, **Quit** |

### Whale icon states

| Icon | Meaning |
|---|---|
| Animated whale | Docker Desktop is starting or stopping |
| Steady whale | Engine is running and ready |
| Whale with error / exclamation | Engine failed — open **Troubleshoot** and check logs |

---

## 7. Key Settings

| Setting (Settings →) | Purpose |
|---|---|
| **General → Start Docker Desktop when you sign in** | Auto-start on login (the desktop equivalent of `systemctl enable docker`) |
| **General → Use WSL 2 based engine** (Windows) | Choose WSL 2 vs Hyper-V backend |
| **Resources → Advanced** | CPU, memory, swap and disk image size (Hyper-V / macOS / Linux) |
| **Resources → WSL Integration** | Make `docker` available inside chosen WSL distros |
| **Resources → File sharing** | Folders that can be bind-mounted into containers |
| **Resources → Network** | Proxy and DNS settings |
| **Docker Engine** | Edit the daemon JSON (`daemon.json`) |
| **Kubernetes** | Enable a local single-node cluster |

When using the WSL 2 backend, memory limits are set in `%UserProfile%\.wslconfig`:

```ini
[wsl2]
memory=4GB
processors=4
swap=2GB
```

Apply with `wsl --shutdown`, then restart Docker Desktop.

---

## 8. Switching Container Types (Windows Pro / Enterprise)

```powershell
# Switch to Windows containers
& "C:\Program Files\Docker\Docker\DockerCli.exe" -SwitchWindowsEngine

# Switch back to Linux containers
& "C:\Program Files\Docker\Docker\DockerCli.exe" -SwitchLinuxEngine
```

You can also right-click the tray whale icon → **Switch to Windows containers… / Switch to Linux containers…**

---

## 9. Everyday Commands (same as Engine)

Once Docker Desktop is running, all standard commands work from any terminal:

```bash
docker ps                      # Running containers
docker compose up -d           # Start a compose project
docker compose logs -f         # Follow logs
docker system df               # Disk usage by Docker
docker system prune -a         # Clean unused data
```

See [`README_REFERENCE.md`](./README_REFERENCE.md) for the full command list.

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| *Docker Desktop stopped / engine not starting* | Tray icon → **Troubleshoot** → **Restart**; then `wsl --shutdown` and relaunch |
| *"Virtualization must be enabled"* | Enable Intel VT-x / AMD-V (SVM) in BIOS/UEFI; on Windows confirm Task Manager → Performance → CPU shows *Virtualization: Enabled* |
| *WSL 2 installation is incomplete* | Run `wsl --update` and `wsl --install` in an admin PowerShell, then reboot |
| *`error during connect … dockerDesktopLinuxEngine`* | Docker Desktop is not running — start it and wait for *Engine running* |
| *Disk full / slow* | `docker system df`, then `docker system prune -a`; reduce disk image size in Settings → Resources |
| *`docker` not found in WSL distro* | Settings → Resources → WSL Integration → enable the distro |
| *Hyper-V and WSL conflicts* | Make sure Windows features **Virtual Machine Platform** and **Windows Subsystem for Linux** are on |
| *Reset everything* | Troubleshoot → **Clean / Purge data** (deletes all images, containers and volumes) or **Reset to factory defaults** |

Enable required Windows features manually:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Collect diagnostics: tray icon → **Troubleshoot** → **Get support / Gather diagnostics**.

---

## 💡 Tips

- Leave Docker Desktop running while you use `docker` commands — the daemon lives inside it.
- Prefer the **WSL 2 backend** on Windows; keep project files inside the WSL filesystem for much faster bind mounts.
- Turn on *Start Docker Desktop when you sign in* if you use containers daily.
- Use Docker Desktop on PCs and Macs; use **Docker Engine** on servers (Linux, Windows Server).
- `docker compose down -v` still permanently deletes volumes — Desktop doesn't change that.

---

*See [`README.md`](./README.md) for an overview | [`README_WINDOWS.md`](./README_WINDOWS.md) for Windows Server | [`README_LINUX.md`](./README_LINUX.md) for Linux servers | [`README_REFERENCE.md`](./README_REFERENCE.md) for commands*
