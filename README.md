# Pop!_OS Setup for Theodolos

RTX 3090 workstation setup.

## Post-Install Setup

Run after fresh Pop!_OS install:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essentials
sudo apt install -y git curl wget zsh build-essential cmake ninja-build

# Verify GPU
nvidia-smi

# Mount backup drive
sudo mkdir -p /mnt/backup
sudo mount /dev/sda1 /mnt/backup

# Restore dotfiles
cp -a /mnt/backup/pop-migration/.ssh ~/
cp /mnt/backup/pop-migration/.env_vars ~/
cp /mnt/backup/pop-migration/.gitconfig ~/
cp /mnt/backup/pop-migration/.modal.toml ~/
cp /mnt/backup/pop-migration/.zshrc ~/
cp /mnt/backup/pop-migration/.zshenv ~/
cp /mnt/backup/pop-migration/.bashrc ~/
cp /mnt/backup/pop-migration/.profile ~/
cp /mnt/backup/pop-migration/.p10k.zsh ~/
cp -a /mnt/backup/pop-migration/.oh-my-zsh ~/
cp -a /mnt/backup/pop-migration/.powerlevel10k ~/
cp -a /mnt/backup/pop-migration/.claude ~/
cp /mnt/backup/pop-migration/.claude.json ~/

# Restore configs
mkdir -p ~/.config
cp -a /mnt/backup/pop-migration/.config/nvim ~/.config/
cp -a /mnt/backup/pop-migration/.config/gh ~/.config/

# Fix SSH permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# Change shell to zsh
chsh -s $(which zsh)

# Restore projects
cp -a /mnt/backup/pop-migration/cuda ~/
cp -a /mnt/backup/pop-migration/mc ~/
cp -a /mnt/backup/pop-migration/rs ~/
cp -a /mnt/backup/pop-migration/dolphin ~/
cp -a /mnt/backup/pop-migration/book-maker ~/
mkdir -p ~/py
cp -a /mnt/backup/pop-migration/py/* ~/py/
```

## Install Dev Tools

```bash
# uv (Python)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Node (for Claude Code)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Claude Code
npm install -g @anthropic-ai/claude-code
```

## CUDA Toolkit

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y cuda-toolkit-12-6

# Add to path (already in .zshrc if restored)
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.zshrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.zshrc
```

## Mount Data Drives Permanently

```bash
# Get UUIDs
sudo blkid

# Edit fstab
sudo nano /etc/fstab

# Add:
# UUID=<nvme0n1p1-uuid> /data0 ext4 defaults 0 2
# UUID=<nvme2n1p1-uuid> /data1 ext4 defaults 0 2

# Create mount points and mount
sudo mkdir -p /data0 /data1
sudo mount -a
```

## Reboot

```bash
sudo reboot
```
