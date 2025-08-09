# ADB (Android Debug Bridge) Examples and Commands

## Overview
This document provides comprehensive examples and use cases for Android Debug Bridge (ADB) commands.

## Prerequisites
- Android SDK Platform Tools installed
- USB debugging enabled on Android device
- Device connected via USB or Wi-Fi

## Basic ADB Commands

### 1. Device Connection and Status
```bash
# Check connected devices
adb devices

# List devices with detailed info
adb devices -l

# Check device status
adb get-state

# Get device serial number
adb get-serialno
```

### 2. App Management
```bash
# Install an APK
adb install app.apk

# Install with reinstall if exists
adb install -r app.apk

# Install with downgrade allowed
adb install -r -d app.apk

# Uninstall app
adb uninstall com.example.app

# List installed packages
adb shell pm list packages

# List system packages
adb shell pm list packages -s

# List 3rd party packages
adb shell pm list packages -3
```

### 3. File Operations
```bash
# Push file to device
adb push localfile.txt /sdcard/

# Pull file from device
adb pull /sdcard/file.txt ./local/

# Copy entire directory
adb push ./myfolder/ /sdcard/myfolder/

# Create directory on device
adb shell mkdir /sdcard/newfolder
```

### 4. Device Information
```bash
# Get device properties
adb shell getprop

# Get specific property
adb shell getprop ro.build.version.release

# Get screen resolution
adb shell wm size

# Get screen density
adb shell wm density

# Get battery info
adb shell dumpsys battery

# Get memory info
adb shell dumpsys meminfo
```

### 5. Logcat Examples
```bash
# View all logs
adb logcat

# Clear logs
adb logcat -c

# Filter by tag
adb logcat -s "MyAppTag"

# Filter by priority
adb logcat *:E

# Save logs to file
adb logcat -d > logs.txt

# Filter by package
adb logcat --pid=$(adb shell pidof com.example.app)
```

### 6. Screen and Input
```bash
# Take screenshot
adb shell screencap -p /sdcard/screenshot.png

# Record screen
adb shell screenrecord /sdcard/screen.mp4

# Simulate tap
adb shell input tap 500 1500

# Simulate swipe
adb shell input swipe 500 1500 500 500

# Simulate text input
adb shell input text "Hello World"

# Simulate key press
adb shell input keyevent 26  # Power button
```

### 7. Advanced Examples

#### Example 1: Automated Testing Script
```bash
#!/bin/bash
# test_app.sh

PACKAGE="com.example.myapp"
APK_PATH="./app-debug.apk"

echo "Installing app..."
adb install -r $APK_PATH

echo "Starting app..."
adb shell monkey -p $PACKAGE -c android.intent.category.LAUNCHER 1

echo "Waiting for app to load..."
sleep 5

echo "Taking screenshot..."
adb shell screencap -p /sdcard/test_screenshot.png
adb pull /sdcard/test_screenshot.png ./test_results/

echo "Running tests..."
adb shell am instrument -w com.example.myapp.test/androidx.test.runner.AndroidJUnitRunner

echo "Uninstalling app..."
adb uninstall $PACKAGE
```

#### Example 2: Performance Monitoring
```bash
#!/bin/bash
# monitor_performance.sh

PACKAGE="com.example.myapp"

# Start app
adb shell am start -n $PACKAGE/.MainActivity

# Monitor CPU usage
adb shell top -n 1 | grep $PACKAGE

# Monitor memory usage
adb shell dumpsys meminfo $PACKAGE

# Monitor battery usage
adb shell dumpsys batterystats | grep $PACKAGE

# Generate battery report
adb shell dumpsys batterystats --reset
# ... use app ...
adb shell dumpsys batterystats > battery_report.txt
```

#### Example 3: Wi-Fi Debugging Setup
```bash
# Enable Wi-Fi debugging
adb tcpip 5555

# Find device IP
adb shell ip route | awk '{print $9}'

# Connect via Wi-Fi
adb connect 192.168.1.100:5555

# Disconnect
adb disconnect 192.168.1.100:5555
```

### 8. System Commands
```bash
# Reboot device
adb reboot

# Reboot to bootloader
adb reboot bootloader

# Reboot to recovery
adb reboot recovery

# Get root access
adb root

# Remount system as writable
adb remount

# Execute shell command
adb shell "ls -la /system"

# Run interactive shell
adb shell
```

### 9. Backup and Restore
```bash
# Backup app data
adb backup -apk -shared -all -f backup.ab

# Restore from backup
adb restore backup.ab

# Backup specific package
adb backup -apk $PACKAGE -f app_backup.ab
```

### 10. Development Workflow
```bash
# Build and install debug APK
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Clear app data
adb shell pm clear com.example.myapp

# Force stop app
adb shell am force-stop com.example.myapp

# Start specific activity
adb shell am start -n com.example.myapp/.MainActivity

# Send broadcast
adb shell am broadcast -a com.example.myapp.MY_ACTION
```

## Common Issues and Solutions

### Device Not Found
```bash
# Check USB debugging
adb kill-server
adb start-server

# Check USB connection
lsusb  # Linux
system_profiler SPUSBDataType  # macOS
```

### Permission Denied
```bash
# Grant permissions
adb shell pm grant com.example.app android.permission.WRITE_EXTERNAL_STORAGE
```

### Installation Failed
```bash
# Check for existing installation
adb shell pm list packages | grep your.package

# Uninstall first
adb uninstall your.package
```

## Useful Aliases
Add to your shell profile:
```bash
alias adb-devices="adb devices"
alias adb-screenshot="adb shell screencap -p /sdcard/screenshot.png && adb pull /sdcard/screenshot.png"
alias adb-record="adb shell screenrecord /sdcard/screen.mp4"
alias adb-install="adb install -r"
alias adb-uninstall="adb uninstall"
```

## Python ADB Wrapper Example
```python
import subprocess
import re

class ADBDevice:
    def __init__(self, serial=None):
        self.serial = serial
        self.adb_cmd = ['adb'] if not serial else ['adb', '-s', serial]
    
    def run_command(self, cmd):
        full_cmd = self.adb_cmd + cmd
        result = subprocess.run(full_cmd, capture_output=True, text=True)
        return result.stdout.strip(), result.stderr.strip()
    
    def get_devices(self):
        stdout, _ = self.run_command(['devices'])
        devices = []
        for line in stdout.split('\n')[1:]:
            if '\tdevice' in line:
                devices.append(line.split('\t')[0])
        return devices
    
    def install_apk(self, apk_path):
        stdout, stderr = self.run_command(['install', '-r', apk_path])
        return 'Success' in stdout
    
    def take_screenshot(self, local_path):
        self.run_command(['shell', 'screencap', '-p', '/sdcard/temp.png'])
        self.run_command(['pull', '/sdcard/temp.png', local_path])
        self.run_command(['shell', 'rm', '/sdcard/temp.png'])

# Usage
device = ADBDevice()
print(device.get_devices())
device.install_apk('app-debug.apk')
device.take_screenshot('screenshot.png')
