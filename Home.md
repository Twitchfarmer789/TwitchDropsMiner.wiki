# Welcome to the TwitchDropsMiner Wiki! 🎮

This wiki provides comprehensive documentation, troubleshooting guides, and resources for the TwitchDropsMiner application.

## 📚 What is TwitchDropsMiner?

TwitchDropsMiner is an automated application that allows you to efficiently mine Twitch Drops without the need to actively watch streams. It intelligently manages channel switching, drop claiming, and campaign tracking - all while saving bandwidth by not downloading actual stream data.

### Key Features
- **Stream-less mining** - No video/audio download required
- **Automatic channel switching** - Smart prioritization and failover
- **Drop campaign discovery** - Automatic detection of available campaigns
- **Multi-channel tracking** - Monitor up to 199 channels simultaneously
- **GUI Interface** - Easy-to-use graphical interface with dark mode
- **Cross-platform** - Windows, Linux, and source code support

## 🗂️ Wiki Contents

### [Troubleshooting and OS-Specific Notes](Troubleshooting-and-OS%E2%80%90Specific-Notes)

Comprehensive guide covering:
- **Common Issues** - Application won't start, login problems, drops not progressing, performance issues
- **Windows-Specific Notes** - Installation, antivirus false positives, autostart configuration
- **Linux-Specific Notes** - AppImage setup, system requirements, GTK3 dependencies, Wine compatibility
- **Error Handling** - Network errors, API rate limits, stuck drops
- **Planned Improvements** - Upcoming features for error handling and prioritization

## 🚀 Quick Start

1. **Download** the latest release for your platform
2. **Extract** to a permanent location
3. **Run** the executable and log in with your Twitch account
4. **Link accounts** at https://www.twitch.tv/drops/campaigns
5. **Configure** priority games in the Settings tab
6. **Click Reload** to start mining

## 📖 Additional Resources

- **[Main README](https://github.com/Twitchfarmer789/TwitchDropsMiner#readme)** - Detailed feature list and usage instructions
- **[GitHub Issues](https://github.com/Twitchfarmer789/TwitchDropsMiner/issues)** - Report bugs or request features
- **[Releases](https://github.com/Twitchfarmer789/TwitchDropsMiner/releases)** - Download the latest version
- **[Upstream Repository](https://github.com/DevilXD/TwitchDropsMiner)** - Original project by DevilXD

## ⚠️ Important Notes

### About This Fork
This is a fork of [DevilXD/TwitchDropsMiner](https://github.com/DevilXD/TwitchDropsMiner), kept up to date with the latest improvements from upstream. All credit for the core functionality goes to DevilXD and the original contributors.

### Key Warnings
- **Single Account Use**: Do not use the same Twitch account in a browser while mining - this causes conflicts and false progress reports
- **Account Linking Required**: You must link your Twitch account to game accounts at the campaigns page
- **Cookie Security**: The `cookies.jar` file contains your login credentials - keep it secure
- **Antivirus Alerts**: Windows Defender may flag the executable as a false positive due to PyInstaller packaging

## 🔧 Development & Contributing

### Running from Source
```bash
# Install Python 3.10+
pip install -r requirements.txt

# Run the application
python main.py
```

### Building
See the [upstream documentation](https://github.com/DevilXD/TwitchDropsMiner/wiki/Setting-up-the-environment,-building-and-running) for detailed build instructions.

## 🆘 Getting Help

1. **Check the [Troubleshooting Guide](Troubleshooting-and-OS%E2%80%90Specific-Notes)** first
2. **Search [existing issues](https://github.com/Twitchfarmer789/TwitchDropsMiner/issues)**
3. **Create a new issue** with:
   - Operating system and version
   - Application version
   - Detailed description of the problem
   - Steps to reproduce
   - Error messages or logs
   - Screenshots (if applicable)

## 📅 Planned Features

See the [Troubleshooting Guide - Planned Improvements](Troubleshooting-and-OS%E2%80%90Specific-Notes#planned-improvements) section for details on upcoming features:
- Enhanced error handling with exponential backoff
- Improved prioritization system with campaign time tracking
- Memory and performance optimizations
- Better documentation and tutorials

---

*This wiki is actively maintained. Last updated: October 2025*