# Troubleshooting and OS-Specific Notes

Welcome to the TwitchDropsMiner troubleshooting guide! This page covers common issues, OS-specific installation notes, and solutions to help you get the miner running smoothly.

## Table of Contents

- [Common Issues](#common-issues)
- [Windows-Specific Notes](#windows-specific-notes)
- [Linux-Specific Notes](#linux-specific-notes)
- [Error Handling](#error-handling)
- [Planned Improvements](#planned-improvements)

---

## Common Issues

### Application Won't Start

**Symptoms**: Double-clicking the executable does nothing, or it crashes immediately.

**Solutions**:
1. **Check antivirus**: Some antivirus software flags PyInstaller executables as false positives
   - Add an exception for TwitchDropsMiner in your antivirus settings
   - Windows Defender may quarantine the file - restore it from protection history

2. **Missing dependencies** (if running from source):
   ```bash
   pip install -r requirements.txt
   ```

3. **Corrupted download**: Re-download the application from the releases page

### Login Issues

**Symptoms**: Can't log in, or login fails with an error.

**Solutions**:
1. **Clear cookies**: Delete `cookies.jar` and try logging in again
2. **Browser verification**: Complete any 2FA or verification in your browser first
3. **Network issues**: Check your internet connection and firewall settings
4. **Twitch maintenance**: Sometimes Twitch API is down - check https://twitchstatus.com

### Drops Not Progressing

**Symptoms**: The timer stays stuck or doesn't advance.

**Solutions**:
1. **Account linking**: Verify your Twitch account is linked to the game at https://www.twitch.tv/drops/campaigns
2. **Campaign eligibility**: Some campaigns require specific actions (e.g., watching specific streamers)
3. **Stream tags validation**: The miner validates streams - if no valid streams are found, drops won't progress
4. **Browser interference**: Close any browser tabs watching Twitch on the same account
   - **Important**: Using the same account in a browser while mining causes conflicts
5. **Restart the application**: Sometimes a fresh start resolves stuck states

### Memory/Performance Issues

**Symptoms**: High memory usage, slow performance, or crashes after extended use.

**Solutions**:
1. **Reduce tracked channels**: The miner can track up to 199 channels - reduce if needed
2. **Restart periodically**: Restart the app once every 24-48 hours for optimal performance
3. **Close other applications**: Free up system resources
4. **Check for updates**: Newer versions often include performance improvements

### "False Progress" Reports

**Symptoms**: The miner reports progress that doesn't match Twitch's inventory.

**Solutions**:
- This is a known issue when using the same account in a browser simultaneously
- **Solution**: Only use the miner OR the browser, not both at the same time
- Twitch's API sometimes reports incorrect progress - the miner handles this automatically

---

## Windows-Specific Notes

### Installation

1. **Extract properly**: Right-click the ZIP file and select "Extract All" - don't run from inside the ZIP
2. **Permanent location**: Place the extracted folder somewhere permanent (e.g., `C:\Program Files\TwitchDropsMiner`)
3. **Avoid special characters**: Don't use folders with non-English characters in the path

### Antivirus False Positives

**Issue**: Windows Defender or other antivirus software may flag the executable.

**Why this happens**: PyInstaller (used to package the app) has been misused by malware authors, causing legitimate apps to be flagged.

**Solutions**:
1. **Add exception**:
   - Open Windows Security > Virus & threat protection
   - Click "Manage settings" under Virus & threat protection settings
   - Scroll to "Exclusions" and click "Add or remove exclusions"
   - Add the TwitchDropsMiner folder

2. **Verify safety**: Check the file hash against the official release
3. **Run from source**: If concerned, install Python and run from source code

### Autostart Feature

- Autostart is implemented via registry entry at `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- If you move the application folder, you must toggle autostart off and back on
- Check Task Manager > Startup tab to verify autostart status

### Temporary Files

- The executable uses `%TEMP%` directory for temporary runtime files
- Persistent data (cookies, settings) is stored in the application directory
- If experiencing issues, try clearing `%TEMP%` folder

---

## Linux-Specific Notes

### Build Formats

Two formats are available:
1. **AppImage** (Recommended)
   - Self-contained, portable
   - Works on most modern distributions
   - Requires glibc >= 2.35

2. **PyInstaller Build**
   - Alternative format
   - Similar requirements

### Installation

#### AppImage
```bash
chmod +x TwitchDropsMiner-*.AppImage
./TwitchDropsMiner-*.AppImage
```

#### From Source
```bash
# Install Python 3.10+
sudo apt install python3 python3-pip python3-venv

# Clone repository
git clone https://github.com/Twitchfarmer789/TwitchDropsMiner.git
cd TwitchDropsMiner

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run
python main.py
```

### System Requirements

- **glibc**: Version 2.35 or higher
- **Display server**: X11 or Wayland
- **GTK3**: Required for system tray and notifications
- **Desktop environment**: Most modern DEs supported (GNOME, KDE, XFCE, etc.)

### Common Linux Issues

#### Permission Denied
```bash
chmod +x TwitchDropsMiner.AppImage
```

#### Missing GTK3 Libraries
```bash
# Debian/Ubuntu
sudo apt install libgtk-3-0

# Fedora
sudo dnf install gtk3

# Arch
sudo pacman -S gtk3
```

#### System Tray Not Showing

- Some desktop environments need extensions for system tray support:
  - **GNOME**: Install "AppIndicator" extension
  - **KDE**: Should work out of the box
  - **XFCE**: Check panel settings for notification area

### Wine Compatibility

The Windows build works well through Wine:
```bash
wine TwitchDropsMiner.exe
```

---

## Error Handling

### Network Errors

**Common errors**: Connection timeouts, API failures, websocket disconnections

**Current behavior**:
- The application will retry failed requests
- Websocket reconnection is automatic
- Fatal network errors may require restart

**Planned improvements** (see roadmap):
- Enhanced error recovery with exponential backoff
- Graceful degradation when websockets fail
- Better handling of Twitch API rate limits
- Detailed error logging for troubleshooting

### API Rate Limits

**Issue**: Twitch limits API requests to prevent abuse.

**Current behavior**: The miner respects rate limits by spacing requests appropriately.

**If you hit rate limits**:
- Reduce number of tracked channels
- Avoid running multiple instances
- Wait for the rate limit to reset (usually 1 minute)

**Planned improvements**:
- Smarter rate limit handling
- Better feedback when rate-limited
- Automatic request batching

### Stuck Drops

**Issue**: Drop progress stops advancing.

**Troubleshooting steps**:
1. Check if the stream is still online
2. Verify the stream has drops enabled (check tags)
3. Ensure campaign is still active
4. Try switching to a different channel
5. Restart the application

**Planned improvements**:
- Improved state management to prevent stuck drops
- Automatic detection and recovery from stuck states
- Better progress verification against Twitch API

---

## Planned Improvements

The following features are planned to improve reliability and user experience:

### Enhanced Error Handling
- **Automatic retry logic**: Exponential backoff for failed requests
- **Graceful degradation**: Continue operating with limited functionality when websockets fail
- **Better logging**: Detailed error logs for easier troubleshooting
- **Connection resilience**: Improved handling of unstable network connections

### Improved Prioritization System
- **Campaign time tracking**: Prioritize campaigns ending soon
- **Progress estimation**: Show estimated time to complete each campaign
- **Granular controls**: Per-campaign priority settings
- **Smart channel selection**: Choose channels based on stability and viewer count
- **Streamer lists**: Blacklist/whitelist specific streamers

### Stability Improvements
- **Memory optimization**: Reduced memory footprint for long-running sessions
- **CPU efficiency**: Lower CPU usage during idle periods
- **State management**: Better tracking of drop progression to prevent errors
- **Concurrent drops**: Improved handling of multiple drops progressing simultaneously

### Documentation
- **Video tutorials**: Step-by-step setup guides
- **FAQ section**: Answers to common questions
- **Advanced configuration**: Power user settings and customization
- **Troubleshooting flowcharts**: Visual guides for solving problems

---

## Getting Help

If you're still experiencing issues:

1. **Check existing issues**: Search the [GitHub Issues](https://github.com/Twitchfarmer789/TwitchDropsMiner/issues) page
2. **Create a new issue**: Provide detailed information:
   - Operating system and version
   - Application version
   - Steps to reproduce the problem
   - Any error messages or logs
   - Screenshots if applicable

3. **Upstream repository**: This is a fork - some issues may be better addressed at [DevilXD/TwitchDropsMiner](https://github.com/DevilXD/TwitchDropsMiner)

---

## Additional Resources

- **Main README**: [Repository README](https://github.com/Twitchfarmer789/TwitchDropsMiner#readme)
- **Twitch Drops**: https://www.twitch.tv/drops/campaigns
- **Account Linking**: https://www.twitch.tv/settings/connections
- **Twitch Status**: https://twitchstatus.com

---

*Last updated: October 2025*
*This wiki is a living document and will be updated as new issues are discovered and resolved.*