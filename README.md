# 🌙 MoonLinux — Beyond the Ordinary Desktop

\<p align="center">
&#x20; \<img src="assets/MoonLinux_karnel/images/logo/moonlinux-logo-white.png" width="420" alt="MoonLinux Logo">
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/kalilinux175/MoonLinuxv2](https://github.com/kalilinux175/MoonLinuxv2)">
&#x20;   \<img src="[https://img.shields.io/badge/MoonLinux-Official-536dfe?style=for-the-badge&logo=linux&logoColor=white](https://img.shields.io/badge/MoonLinux-Official-536dfe?style=for-the-badge\&logo=linux\&logoColor=white)">
&#x20; \</a>
&#x20; \<img src="[https://img.shields.io/badge/Version-1.0-9c6ade?style=for-the-badge](https://img.shields.io/badge/Version-1.0-9c6ade?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/Desktop-XFCE4-00bcd4?style=for-the-badge](https://img.shields.io/badge/Desktop-XFCE4-00bcd4?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/Platform-64--bit-7c4dff?style=for-the-badge](https://img.shields.io/badge/Platform-64--bit-7c4dff?style=for-the-badge)">
\</p>

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=22&pause=1000&color=8B9FFF&center=true&vCenter=true&width=650&lines=Welcome+to+MoonLinux;A+New+Linux+Desktop+Experience;Designed+for+Performance;Powered+by+Linux](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=600\&size=22\&pause=1000\&color=8B9FFF\&center=true\&vCenter=true\&width=650\&lines=Welcome+to+MoonLinux;A+New+Linux+Desktop+Experience;Designed+for+Performance;Powered+by+Linux)" alt="Animated MoonLinux introduction">
\</p>

\<p align="center">
&#x20; \<i>A new desktop experience. A different perspective. Your own Linux universe.\</i>
\</p>

---

## ✦ About MoonLinux

**MoonLinux** is a customized Debian-based Linux distribution designed to deliver a distinctive desktop experience through custom branding, a carefully configured XFCE4 desktop, a dark lunar-inspired interface, and system management utilities.

Our goal is to create an operating system that combines simplicity, customization, and functionality.

## 🖥️ MoonLinux Desktop

\<p align="center">
&#x20; \<img src="assets/MoonLinux_karnel/images/wallpaper/default-wallpaper.png" width="95%" alt="MoonLinux Desktop Wallpaper">
\</p>

## ✨ Features

| Feature              | Description                     |
| -------------------- | ------------------------------- |
| 🌙 MoonLinux UI      | Custom lunar-themed appearance  |
| 🎨 Custom Wallpapers | MoonLinux default wallpapers    |
| 🚀 Animated Splash   | Custom Plymouth boot animation  |
| 🔐 Custom Login      | MoonLinux LightDM login screen  |
| 📡 Wi-Fi Manager     | NetworkManager connectivity     |
| 🖥️ XFCE4 Desktop    | Lightweight desktop environment |
| 🛠️ Control Center   | MoonLinux system management     |
| 🎭 Custom Icons      | MoonLinux icon collection       |
| ⚡ ISO Builder        | Build your own bootable ISO     |

## 🎨 Interface & Customization

\<p align="center">   \<img src="assets/MoonLinux_karnel/images/splash/boot-splash.png" width="80%" alt="MoonLinux Boot Splash"> \</p>

**Default visual identity:**

- Dark lunar color palette
- Blue and purple accent colors
- Custom MoonLinux logos
- Personalized desktop wallpapers
- Custom login and boot appearance
- Consistent system icons

## 📂 Project Structure

```text
MoonLinux-OS/
│
├── assets/
│   ├── MoonLinux_karnel/
│   │   └── images/
│   │       ├── wallpaper/
│   │       ├── splash/
│   │       ├── logo/
│   │       └── icons/
│   │
│   └── extra/
│
├── config/
│   ├── hooks/
│   └── package-lists/
│
├── desktop/
│   ├── xfce4-desktop.xml
│   ├── lightdm-gtk-greeter.conf
│   └── moonlinux-gtk.css
│
├── plymouth/
│   └── moonlinux/
│
├── tools/
│   ├── moonctl
│   └── moonlinux-control-center.py
│
├── build-iso.sh
├── LICENSE
└── README.md
```

## ⚙️ Build MoonLinux ISO

### Requirements

- Debian or Ubuntu build environment
- 64-bit architecture
- Internet connection
- Sufficient disk space for the live system

### 1. Clone the repository

```bash
git clone https://github.com/kalilinux175/MoonLinuxv2.git
cd MoonLinuxv2/MoonLinux-OS
```

### 2. Install dependencies

```bash
sudo apt update

sudo apt install -y \
  live-build \
  debootstrap \
  squashfs-tools \
  xorriso \
  grub-pc-bin \
  grub-efi-amd64-bin
```

### 3. Build the ISO

```bash
chmod +x build-iso.sh
./build-iso.sh
```

### 4. Find your ISO

Check the build output directory for the generated `.iso` image.

Test it using VirtualBox or another virtual machine before installing it on physical hardware.

## 📡 Network & Wi-Fi

MoonLinux includes NetworkManager integration for managing network connections.

Available utilities include:

- Wi-Fi network connections
- Ethernet connections
- Network status management
- Wireless network configuration
- NetworkManager system service

## 🌌 MoonLinux Gallery

\<p align="center">
&#x20; \<img src="assets/MoonLinux_karnel/images/wallpaper/desktop-background.png" width="48%" alt="MoonLinux Desktop">
&#x20; \<img src="assets/MoonLinux_karnel/images/wallpaper/dark-wallpaper.png" width="48%" alt="MoonLinux Dark Wallpaper">
\</p>

\<p align="center">
&#x20; \<img src="assets/MoonLinux_karnel/images/splash/startup-background.png" width="48%" alt="MoonLinux Startup">
&#x20; \<img src="assets/MoonLinux_karnel/images/splash/shutdown-background.png" width="48%" alt="MoonLinux Shutdown">
\</p>

## 🛠️ Development

MoonLinux is an evolving project. Its desktop environment, branding, utilities, and ISO configuration can be customized as development continues.

Planned improvements:

- [ ] More custom desktop animations
- [ ] MoonLinux theme manager
- [ ] Improved system control center
- [ ] Custom desktop widgets
- [ ] More wallpaper collections
- [ ] Additional system utilities
- [ ] Improved installer experience

## 👨‍💻 Developer & Credits

\<p align="center">
&#x20; \<img src="assets/MoonLinux_karnel/images/logo/moonlinux-icon.png" width="100" alt="MoonLinux Icon">
\</p>

\<p align="center">
&#x20; \*\*Elijah Atienza\*\*

Founder & Developer

**TokemekiAi Company**

**The Shadow Group**

\</p>

---

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/MADE%20WITH-LINUX-536dfe?style=for-the-badge&logo=linux](https://img.shields.io/badge/MADE%20WITH-LINUX-536dfe?style=for-the-badge\&logo=linux)">
&#x20; \<img src="[https://img.shields.io/badge/PROJECT-MOONLINUX-8e6de8?style=for-the-badge](https://img.shields.io/badge/PROJECT-MOONLINUX-8e6de8?style=for-the-badge)">
\</p>

\<p align="center">
&#x20; \*\*🌙 MoonLinux — Your System. Your Universe.\*\*
\</p>
