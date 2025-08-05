# Installation Guide

This guide will walk you through installing Riceify on your Linux system. Choose the installation method that best suits your needs.

## 📋 Prerequisites

### System Requirements
- **Operating System**: Linux (Ubuntu 20.04+, Fedora 33+, Arch Linux, etc.)
- **Architecture**: x86_64 or ARM64
- **Memory**: 512MB RAM minimum (2GB+ recommended)
- **Storage**: 100MB free space minimum (1GB+ recommended)
- **Dependencies**: See [Dependencies](#dependencies) section below

### Dependencies

#### Required Dependencies
- **C++17 Compiler**: GCC 8+, Clang 7+, or MSVC 2019+
- **CMake**: Version 3.16 or higher
- **Make**: GNU Make or Ninja
- **Git**: For source installation

#### Optional Dependencies
- **Boost Libraries**: For enhanced functionality
- **OpenSSL**: For encryption features
- **zlib**: For compression support
- **libcurl**: For cloud integration

## 🚀 Quick Install

The fastest way to get Riceify running on your system.

### One-Line Installation
```bash
curl -sSL https://raw.githubusercontent.com/MadeInLithuania/Riceify/main/install.sh | bash
```

### What the Quick Install Does
1. **Downloads** the latest release
2. **Extracts** the binary to `/usr/local/bin/`
3. **Sets up** basic configuration
4. **Creates** necessary directories
5. **Installs** man pages and documentation

### Verification
After installation, verify Riceify is working:
```bash
riceify --version
riceify --help
```

## 🔧 Install from Source

For users who want the latest features or need to customize the build.

### Step 1: Clone the Repository
```bash
git clone https://github.com/MadeInLithuania/Riceify.git
cd Riceify
```

### Step 2: Install Dependencies

#### Ubuntu/Debian
```bash
sudo apt update
sudo apt install build-essential cmake git libboost-all-dev libssl-dev zlib1g-dev libcurl4-openssl-dev
```

#### Fedora
```bash
sudo dnf install gcc-c++ cmake git boost-devel openssl-devel zlib-devel libcurl-devel
```

#### Arch Linux
```bash
sudo pacman -S base-devel cmake git boost openssl zlib curl
```

#### macOS
```bash
brew install cmake boost openssl zlib curl
```

### Step 3: Build and Install
```bash
# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Build (use all available cores)
make -j$(nproc)

# Install (requires sudo)
sudo make install
```

### Step 4: Verify Installation
```bash
riceify --version
riceify --help
```

## ⚡ Performance Build

For maximum performance and optimization.

### Automated Performance Build
```bash
# Make build script executable
chmod +x build.sh

# Run performance build
./build.sh
```

### What Performance Build Creates
- **Release Build**: Optimized for production use
- **Maximum Optimization**: Highest performance settings
- **Profile-Guided Optimization**: Uses runtime profiling
- **Link Time Optimization**: Whole-program optimization

### Manual Performance Build
```bash
mkdir build && cd build

# Configure with performance options
cmake -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_CXX_FLAGS="-O3 -march=native -mtune=native" \
      -DENABLE_LTO=ON \
      -DENABLE_PGO=ON \
      ..

# Build with all optimizations
make -j$(nproc)

# Install
sudo make install
```

## 📦 Package Manager Installation

### Arch Linux (AUR)
```bash
# Using yay
yay -S riceify

# Using paru
paru -S riceify

# Using manual AUR build
git clone https://aur.archlinux.org/riceify.git
cd riceify
makepkg -si
```

### Ubuntu/Debian (PPA)
```bash
# Add PPA (when available)
sudo add-apt-repository ppa:madeinlithuania/riceify
sudo apt update
sudo apt install riceify
```

### Fedora (COPR)
```bash
# Enable COPR repository (when available)
sudo dnf copr enable madeinlithuania/riceify
sudo dnf install riceify
```

## 🐳 Docker Installation

For containerized environments or isolated testing.

### Pull and Run
```bash
# Pull the official image
docker pull madeinlithuania/riceify:latest

# Run Riceify
docker run -it --rm \
  -v ~/.config:/home/user/.config \
  -v ~/.local:/home/user/.local \
  madeinlithuania/riceify:latest
```

### Build from Dockerfile
```bash
# Clone repository
git clone https://github.com/MadeInLithuania/Riceify.git
cd Riceify

# Build Docker image
docker build -t riceify .

# Run container
docker run -it --rm \
  -v ~/.config:/home/user/.config \
  -v ~/.local:/home/user/.local \
  riceify
```

## 🔧 Post-Installation Setup

### 1. Create Configuration Directory
```bash
mkdir -p ~/.config/riceify
```

### 2. Generate Default Configuration
```bash
riceify --generate-config
```

### 3. Edit Configuration (Optional)
```bash
nano ~/.config/riceify/config.toml
```

### 4. Create Backup Directory
```bash
mkdir -p ~/.local/share/riceify/backups
```

### 5. Set Permissions
```bash
chmod 700 ~/.config/riceify
chmod 700 ~/.local/share/riceify
```

## 🧪 Testing the Installation

### Basic Functionality Test
```bash
# Check version
riceify --version

# Check help
riceify --help

# Test configuration
riceify --test-config

# Check system compatibility
riceify --check-system
```

### Performance Test
```bash
# Run performance benchmarks
riceify --benchmark

# Test backup performance
riceify --test-backup

# Test cache performance
riceify --test-cache
```

## 🔍 Troubleshooting Installation

### Common Issues

#### 1. "Command not found" Error
```bash
# Check if Riceify is in PATH
which riceify

# Add to PATH if needed
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

#### 2. Permission Denied
```bash
# Fix permissions
sudo chown -R $USER:$USER ~/.config/riceify
sudo chown -R $USER:$USER ~/.local/share/riceify
```

#### 3. Missing Dependencies
```bash
# Check missing libraries
ldd $(which riceify)

# Install missing packages
sudo apt install libboost-system1.74 libssl1.1
```

#### 4. Build Failures
```bash
# Clean build directory
rm -rf build
mkdir build && cd build

# Reconfigure with verbose output
cmake -DCMAKE_BUILD_TYPE=Debug ..
make VERBOSE=1
```

### Getting Help
- [Troubleshooting Guide](Troubleshooting.md)
- [GitHub Issues](https://github.com/MadeInLithuania/Riceify/issues)
- [Community Support](Community-Resources.md)

## 🔄 Updating Riceify

### Automatic Updates
```bash
# Check for updates
riceify --check-updates

# Update automatically
riceify --update
```

### Manual Updates
```bash
# For source installation
cd Riceify
git pull
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install

# For package manager
sudo apt update && sudo apt upgrade riceify  # Ubuntu/Debian
sudo dnf update riceify                      # Fedora
yay -Syu riceify                            # Arch Linux
```

## 🗑️ Uninstalling Riceify

### Remove Binary
```bash
# For manual installation
sudo rm /usr/local/bin/riceify
sudo rm -rf /usr/local/share/riceify

# For package manager
sudo apt remove riceify  # Ubuntu/Debian
sudo dnf remove riceify  # Fedora
sudo pacman -R riceify   # Arch Linux
```

### Remove Configuration
```bash
# Remove user configuration
rm -rf ~/.config/riceify
rm -rf ~/.local/share/riceify

# Remove system configuration
sudo rm -rf /etc/riceify
```

## 📚 Next Steps

After successful installation:

1. **[Quick Start Guide](Quick-Start.md)** - Get up and running in minutes
2. **[Configuration Guide](Configuration.md)** - Set up Riceify for your needs
3. **[Rice Management](Rice-Management.md)** - Learn to save and manage rices
4. **[Backup System](Backup-System.md)** - Understand the backup features

## 🤝 Need Help?

- **Installation Issues**: [Troubleshooting](Troubleshooting.md)
- **Configuration Help**: [Configuration Guide](Configuration.md)
- **Community Support**: [Community Resources](Community-Resources.md)
- **Bug Reports**: [GitHub Issues](https://github.com/MadeInLithuania/Riceify/issues)

---

**Last Updated**: January 15, 2024  
**Installation Guide Version**: 1.2.0