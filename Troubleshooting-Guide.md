## Troubleshooting Guide

Some common issues and their solutions are shown here.

### Service 'org.kde.klipper' does not exist (only occurs on Linux)

This issue occurs when KDE is installed but not being used. cmd2 checks if klipper exists, and if so, tries to start it, which fails when KDE is not in use. To remedy this issue, you can install xclip with your distro's package manager.