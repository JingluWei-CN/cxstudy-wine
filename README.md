## cxstudy-wine 项目 README.md

## 项目概述

该项目包含重新整理后的[学习通](https://www.chaoxing.com/)（cxstudy）Windows端应用程序，专为在Wine容器中运行而设计。通过本项目，用户可以在Arch Linux及其衍生发行版上轻松部署学习通应用，享受一键式安装的便利。对于其他Linux发行版（如Ubuntu等），用户需根据提供的指南进行手动安装。

## 项目地址

- **Git仓库地址**: 

	[https://gitcode.com/JingluWei_chn/cxstudy-wine.git](https://gitcode.com/JingluWei_chn/cxstudy-wine.git) 

	[https://github.com/JingluWei-CN/cxstudy-wine.git](https://github.com/JingluWei-CN/cxstudy-wine.git)
 
 - **AUR仓库地址**:
 	
    [https://aur.archlinux.org/packages/cxstudy-wine](https://aur.archlinux.org/packages/cxstudy-wine)

## 安装指南

### Arch Linux 及衍生发行版

对于Arch Linux用户，可以通过AUR（Arch User Repository）仓库搜索并安装`cxstudy-wine`包，实现一键式部署。

1. **启用AUR支持**（如果尚未启用）:
   - 编辑`/etc/pacman.conf`文件，取消注释或添加以下行以启用AUR支持（使用``yay``、`paru`等AUR助手可简化此过程）:
     ```
     [archlinuxcn]
     Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
     ```
   - 保存后导入``GPG keyring``：
     ```
     pacman -Sy archlinuxcn-keyring
     ```
   - 安装``yay``或者``paru``：
     ```bash
     sudo pacman -S yay
     # 或
     sudo pacman -S paru
     ```
   

2. **使用AUR助手安装**:
   - 打开终端，运行以下命令之一来安装`cxstudy-wine`:
     ```bash
     yay -S cxstudy-wine
     # 或
     paru -S cxstudy-wine
     ```

 3. **配置Wine并启动cxstudy-wine**
    - 首先，对Windows字体进行字体替换。在工作目录新建fontconfig.reg，并使用编辑器添加以下内容。保存后启动终端，跳转到工作目录。通过执行 ```wine regedit ./chs.reg```即可导入以上条目：
      ```
      REGEDIT4

      [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\FontSubstitutes]
      "MS Shell Dlg"="Noto Sans CJK SC"
      "MS Shell Dlg 2"="Noto Sans CJK SC"
      "SimSun"="Noto Sans CJK SC"
      "Microsoft YaHei"="Noto Sans CJK SC"
      ```
     - 在终端中运行`winecfg`，调整缩放等选项。
     - 在应用软件启动器中找到学习通，并运行。如果在应用软件启动器中无法找到学习通，请打开`/usr/share/applications`目录中寻找`cxstudy-wine.desktop`文件。


### 其他Linux发行版（如Ubuntu）

对于非Arch Linux系统，由于无法直接使用AUR，用户需要手动安装Wine环境并配置学习通应用。以下是一个大致的指南:

1. **安装Wine**:
   - 根据您的Linux发行版，从官方仓库或PPA安装最新版本的Wine。例如，在Ubuntu上可以使用以下命令:
     ```bash
     sudo dpkg --add-architecture i386 
     wget -nc https://dl.winehq.org/wine-builds/ubuntu/dists/$(lsb_release -sc)/main/binary-i386/Release
     wget -nc https://dl.winehq.org/wine-builds/ubuntu/dists/$(lsb_release -sc)/main/binary-amd64/Release
     wget -nc -O winehq.key https://dl.winehq.org/wine-builds/winehq.key
     sudo apt-key add winehq.key
     sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ $(lsb_release -sc) main'
     sudo apt update
     sudo apt install --install-recommends winehq-stable
     ```

2. **下载并配置学习通应用**:
   - 从本项目仓库或者其他可靠来源下载学习通Windows版压缩包。
   - 将此压缩包解压在指定的用户目录（最好是在`./wine/drive_c/Program Files`文件夹内)。
   - 可能需要手动配置Wine环境变量或注册表项以确保应用正常运行，具体配置方法可参考项目文档或社区讨论，字体替换请参考Arch Linux安装方式中的方法。
   - 使用`chmod`对该项目文件夹进行赋权后，运行文件夹下的`cxstudy.exe`启动应用。

3. **创建桌面快捷方式（可选）**:
   - 为方便使用，可以创建学习通应用的桌面快捷方式。这通常涉及编写一个`.desktop`文件并放置在`~/.local/share/applications/`目录下。在本项目仓库中已包含编辑好的`cxstudy-wine.desktop`文件。您可以将此文件复制至桌面或者`/usr/share/applications`文件夹并使用`chmod`赋权后运行使用。
   
## 项目依赖

- **Wine**: 版本需大于等于9.22，用于运行Windows应用程序。
- **wine-mono** 和 **wine-gecko**: Wine的依赖项，提供.NET运行环境和HTML渲染支持。
- **noto-fonts-cjk**: 提供中日韩文字体支持，确保应用内文字正常显示。
- **tar** 和 **git**: 用于解压和拉取项目源码。

## 贡献与反馈

欢迎任何形式的贡献，包括但不限于代码提交、问题报告、功能建议等。请通过Git仓库的Issues和Pull Requests功能参与项目改进。

## 许可证

本项目采用[MIT](https://opensource.org/licenses/MIT)许可证进行开源，详情请参见项目根目录下的`LICENSE`文件。

---

希望这个README.md文件能够帮助用户更好地理解和使用`cxstudy-wine`项目！