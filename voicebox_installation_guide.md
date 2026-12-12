<br><br><br><br>

<h1 align="center">S.H.I.E.L.D.S</h1>
<h3 align="center">SYNERGISTIC HIGH IMPACT ENGINEERING FOR LAYERED DEFENSE SYSTEMS</h3>
<h3 align="center">ADAPT FAST - FAIL FAST - FIX FASTER - THE FUTURE BELONGS TO THOSE WHO BUILD IT</h3>

<br><br><br><br>

<p align="center">
    <a href="https://github.com/shieldsone" target="_blank" rel="noopener noreferrer">
        <img src="https://img.shields.io/badge/S.H.I.E.L.D.S%20-%20GitHub-2DA44E?style=for-the-badge&labelColor=000000&logo=github&logoColor=white"
             alt="S.H.I.E.L.D.S GitHub"
             style="margin: 12px;">
    </a>
</p>


<br><br><br><br>

<h1 align="center">Voicebox Installation Guide.</h1>
<h3 align="center">Complete Build-from-Source Documentation for Linux Systems.</h3>

<br><br><br><br>

### DISCLAIMER AND IMPORTANT NOTES

### Before You Begin

**Please read these important notes before proceeding with the installation:**

1. **Pre-built Binaries**: Voicebox does not currently provide pre-built Linux binaries. Building from source is required and takes approximately 15-30 minutes depending on your system.

2. **System Requirements**:
   - Minimum 8GB RAM (16GB+ recommended)
   - 10GB free disk space (models and dependencies)
   - Python 3.11 or 3.12 (3.11 recommended for best compatibility)
   - Internet connection for downloading dependencies

3. **GPU Support**: Voicebox supports multiple GPU backends:
   - NVIDIA CUDA (auto-detected)
   - AMD ROCm (auto-configured)
   - Intel Arc (IPEX/XPU)
   - CPU fallback (works everywhere, slower)

4. **No GitHub Account Required**: All commands in this guide use public package repositories. You will never be asked for GitHub credentials.

5. **Browser-Only Setup**: If you prefer not to build the desktop GUI, you can use the browser interface. Instructions are included in the "Running Voicebox" section.

6. **Container/BoxBuddy Users**: If you are using a container environment, refer to the container-specific notes in the Troubleshooting section.

<br>

## TABLE OF CONTENTS

1. [Standard Filepaths](#standard-filepaths)
2. [Installation Overview](#installation-overview)
3. [Ubuntu/Debian Installation](#ubuntudebian-installation)
4. [Fedora/RHEL Installation](#fedorarhel-installation)
5. [CachyOS/Arch Installation](#cachyosarch-installation)
6. [Post-Installation: Running Voicebox](#post-installation-running-voicebox)
7. [Troubleshooting](#troubleshooting)
8. [Build Artifacts Reference](#build-artifacts-reference)

<br>

## Standard Filepaths

| Distribution | Default Workspace Path |
|--------------|------------------------|
| Ubuntu/Debian | `/home/ubuntu/voicebox` |
| Fedora/RHEL | `/home/fedora/voicebox` |
| CachyOS/Arch | `/home/cachy/voicebox` |

*Note: Adjust paths according to your username.*

<br>

## Installation Overview

```mermaid
flowchart TD
    A[Start] --> B[Install System Dependencies]
    B --> C[Install Rust]
    C --> D[Install Just]
    D --> E[Install Bun]
    E --> F[Clone Repository]
    F --> G[Create Python Virtual Environment]
    G --> H[Install Python Dependencies]
    H --> I[Run Just Setup]
    I --> J[Build Server Binary]
    J --> K[Build Desktop App - Optional]
    K --> L[Run Voicebox]
    
    style A fill:#2d2d2d,color:#fff
    style B fill:#2d2d2d,color:#fff
    style C fill:#2d2d2d,color:#fff
    style D fill:#2d2d2d,color:#fff
    style E fill:#2d2d2d,color:#fff
    style F fill:#2d2d2d,color:#fff
    style G fill:#2d2d2d,color:#fff
    style H fill:#2d2d2d,color:#fff
    style I fill:#2d2d2d,color:#fff
    style J fill:#2d2d2d,color:#fff
    style K fill:#2d2d2d,color:#fff
    style L fill:#2d2d2d,color:#fff
```

<br>

## Ubuntu/Debian Installation

### 1. System Dependencies

```bash
sudo apt update
sudo apt install -y \
    build-essential \
    curl \
    wget \
    file \
    git \
    libssl-dev \
    libgtk-3-dev \
    libwebkit2gtk-4.0-dev \
    libwebkit2gtk-4.1-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    pkg-config \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    libxdo-dev \
    libxcb-shape0-dev \
    libxcb-xfixes0-dev \
    libxcb1-dev \
    libxcb-util-dev \
    libxcb-util1 \
    libxcb-util0-dev
```

### 2. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Choose default installation (option 1)
source ~/.cargo/env
rustc --version  # Verify installation
```

### 3. Install Just

```bash
cargo install just
export PATH="$HOME/.cargo/bin:$PATH"
just --version  # Verify installation
```

### 4. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
bun --version  # Verify installation
```

### 5. Clone Repository

```bash
git clone https://github.com/jamiepine/voicebox.git
cd ~/voicebox
```

### 6. Setup and Build

```bash
# This creates venv and installs all dependencies
just setup

# Build the server binary
just build

# The binary will be at: tauri/src-tauri/target/release/bundle/
```

<br>

## Fedora/RHEL Installation

### 1. System Dependencies

```bash
sudo dnf update -y
sudo dnf groupinstall -y "Development Tools" "C Development Tools and Libraries"
sudo dnf install -y \
    curl \
    wget \
    file \
    git \
    openssl-devel \
    gtk3-devel \
    webkit2gtk4.1-devel \
    libappindicator-gtk3-devel \
    librsvg2-devel \
    pkg-config \
    python3 \
    python3-pip \
    python3-devel \
    xdotool \
    libxcb-devel \
    libxcb-util-devel \
    libxcb-util1 \
    libxcb-util1-devel \
    libxcb-util0-devel \
    alsa-lib-devel \
    libsoup3-devel \
    cairo-devel \
    pango-devel \
    gdk-pixbuf2-devel \
    atk-devel \
    libxkbcommon-devel
```

### 2. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Choose default installation (option 1)
source ~/.cargo/env
rustc --version  # Verify installation
```

### 3. Install Just

```bash
cargo install just
export PATH="$HOME/.cargo/bin:$PATH"
just --version  # Verify installation
```

### 4. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
bun --version  # Verify installation
```

### 5. Clone Repository

```bash
git clone https://github.com/jamiepine/voicebox.git
cd ~/voicebox
```

### 6. Setup and Build

```bash
# This creates venv and installs all dependencies
just setup

# Build the server binary
just build

# The binary will be at: tauri/src-tauri/target/release/bundle/
```

<br>

## CachyOS/Arch Installation

### 1. System Dependencies

```bash
sudo pacman -Syu
sudo pacman -S --needed \
    base-devel \
    curl \
    wget \
    file \
    git \
    openssl \
    gtk3 \
    webkit2gtk \
    libappindicator-gtk3 \
    librsvg \
    pkg-config \
    python \
    python-pip \
    python-virtualenv \
    xdotool \
    libxcb \
    alsa-lib \
    libsoup3 \
    cairo \
    pango \
    gdk-pixbuf2 \
    atk \
    libxkbcommon
```

### 2. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Choose default installation (option 1)
source ~/.cargo/env
rustc --version  # Verify installation
```

### 3. Install Just

```bash
cargo install just
export PATH="$HOME/.cargo/bin:$PATH"
just --version  # Verify installation
```

### 4. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
bun --version  # Verify installation
```

### 5. Clone Repository

```bash
git clone https://github.com/jamiepine/voicebox.git
cd ~/voicebox
```

### 6. Setup and Build

```bash
# This creates venv and installs all dependencies
just setup

# Build the server binary
just build

# The binary will be at: tauri/src-tauri/target/release/bundle/
```

<br>

## Post-Installation: Running Voicebox

### Option A: Run the Server Only (API Access)

```bash
cd ~/voicebox
source backend/venv/bin/activate
uvicorn backend.main:app --host 0.0.0.0 --port 17493
```

- API Documentation: `http://localhost:17493/docs`
- Health Check: `http://localhost:17493/health`

### Option B: Run with Web UI (Browser Interface)

**Terminal 1 - Start Backend:**
```bash
cd ~/voicebox
source backend/venv/bin/activate
uvicorn backend.main:app --host 0.0.0.0 --port 17493
```

**Terminal 2 - Start Web UI:**
```bash
cd ~/voicebox
just dev-web
```

Open `http://localhost:5173` in your browser.

### Option C: Run Desktop Application

**Standalone Binary:**
```bash
~/voicebox/tauri/src-tauri/target/release/voicebox
```

**Install Deb Package (Ubuntu/Debian):**
```bash
sudo dpkg -i ~/voicebox/tauri/src-tauri/target/release/bundle/deb/Voicebox_*.deb
```

**Install RPM Package (Fedora/RHEL):**
```bash
sudo dnf install ~/voicebox/tauri/src-tauri/target/release/bundle/rpm/Voicebox-*.rpm
```

### Option D: Development Mode

```bash
cd ~/voicebox
just dev
```

This runs backend with auto-reload and launches the desktop UI.

<br>

## Troubleshooting

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| `just` command not found | `export PATH="$HOME/.cargo/bin:$PATH"` and add to `.bashrc` |
| `bun` command not found | `source ~/.bashrc` or restart terminal |
| Missing `webkit2gtk` | Ubuntu: `sudo apt install libwebkit2gtk-4.0-dev`<br>Fedora: `sudo dnf install webkit2gtk4.1-devel`<br>Arch: `sudo pacman -S webkit2gtk` |
| `PackageNotFoundError: qwen-tts` | Activate venv: `source backend/venv/bin/activate`<br>`pip install -U qwen-tts` |
| `importlib_metadata` missing | `source backend/venv/bin/activate`<br>`pip install importlib-metadata` |
| Sidecar binary not found | `mkdir -p tauri/src-tauri/binaries`<br>`cp backend/dist/voicebox-server tauri/src-tauri/binaries/voicebox-server-$(rustc --print host-tuple)` |
| `pedalboard` missing | `source backend/venv/bin/activate`<br>`pip install pedalboard` |
| Desktop app crashes on launch | Run from terminal to see error: `~/voicebox/tauri/src-tauri/target/release/voicebox` |
| NetworkError when fetching | Ensure backend is running: `curl http://localhost:17493/health` |

### Container/BoxBuddy Specific Issues

| Issue | Solution |
|-------|----------|
| Port not accessible | Start server with `--host 0.0.0.0` |
| Missing display for desktop | Use browser-only setup (Option B) |
| `pkg-config` errors | Set `export PKG_CONFIG_PATH=/usr/lib64/pkgconfig:$PKG_CONFIG_PATH` |
| Root CA certificates | Install `ca-certificates`: `sudo dnf install ca-certificates` |

### Python Version Issues

If you encounter Python version compatibility issues:

**For Python 3.11 (Recommended):**
```bash
# Ubuntu/Debian
sudo apt install python3.11 python3.11-venv python3.11-dev

# Fedora/RHEL
sudo dnf install python3.11 python3.11-devel

# Arch
sudo pacman -S python311
```

**Create fresh venv with Python 3.11:**
```bash
cd ~/voicebox
rm -rf backend/venv
python3.11 -m venv backend/venv
source backend/venv/bin/activate
pip install -r backend/requirements.txt
pip install -U qwen-tts pedalboard fastmcp importlib-metadata
deactivate
just build
```

<br>


## Build Artifacts Reference

### Complete Output Locations

| Artifact | Command | Location |
|----------|---------|----------|
| CPU Server | `just build-server` | `backend/dist/voicebox-server` |
| CUDA Server | `python backend/build_binary.py --cuda` | `backend/dist/voicebox-server-cuda/` |
| ROCm Server | `python backend/build_binary.py --rocm` | `backend/dist/voicebox-server-rocm/` |
| MCP Shim | `python backend/build_binary.py --shim` | `backend/dist/voicebox-mcp` |
| Deb Package | `just build-tauri` | `tauri/src-tauri/target/release/bundle/deb/` |
| RPM Package | `just build-tauri` | `tauri/src-tauri/target/release/bundle/rpm/` |
| AppImage | `just build-tauri` | `tauri/src-tauri/target/release/bundle/appimage/` |
| Web Static | `just build-web` | `web/dist/` |
| Desktop Binary | `just build-tauri` | `tauri/src-tauri/target/release/voicebox` |

### Build Commands Summary

| Command | Description |
|---------|-------------|
| `just setup` | Create venv and install all dependencies |
| `just build` | Build CPU server + desktop app |
| `just build-server` | Build only the CPU server binary |
| `just build-tauri` | Build only the desktop app |
| `just build-web` | Build static web files |
| `just dev` | Run backend + desktop in dev mode |
| `just dev-web` | Run backend + web in dev mode |
| `just dev-backend` | Run only backend in dev mode |
| `just clean` | Clean build artifacts |


<br>

## Quick Start Checklist

```bash
# Ubuntu/Debian
sudo apt install -y build-essential curl wget file git libssl-dev libgtk-3-dev libwebkit2gtk-4.0-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev pkg-config python3 python3-pip python3-venv python3-dev

# Fedora/RHEL
sudo dnf install -y curl wget file git openssl-devel gtk3-devel webkit2gtk4.1-devel libappindicator-gtk3-devel librsvg2-devel pkg-config python3 python3-pip python3-devel alsa-lib-devel libsoup3-devel

# Arch
sudo pacman -S --needed base-devel curl wget file git openssl gtk3 webkit2gtk libappindicator-gtk3 librsvg pkg-config python python-pip python-virtualenv alsa-lib libsoup3

# Common for all distributions
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
cargo install just
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc
git clone https://github.com/jamiepine/voicebox.git
cd voicebox
just setup
just build

# For browser-only usage
source backend/venv/bin/activate
uvicorn backend.main:app --host 0.0.0.0 --port 17493
# In another terminal
just dev-web
# Open http://localhost:5173
```

<br>

## Support and Resources

- **Official Website**: [voicebox.sh](https://voicebox.sh)
- **Documentation**: [docs.voicebox.sh](https://docs.voicebox.sh)
- **GitHub Repository**: [github.com/jamiepine/voicebox](https://github.com/jamiepine/voicebox)
- **Report Issues**: [GitHub Issues](https://github.com/jamiepine/voicebox/issues)
- **Troubleshooting Guide**: [docs.voicebox.sh/overview/troubleshooting](https://docs.voicebox.sh/overview/troubleshooting)


<br><br><br><br>
