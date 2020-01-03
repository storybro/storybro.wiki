## Troubleshooting Guide

Some common issues and their solutions are shown here.

### ERROR: Package 'storybro' requires a different Python (on Linux)

You might still be able to install Storybro with your default Python, if it's **OLDER than 3.8**. Check which version it is with `python3 --version`. Then change the line starting with `python = ` in pyproject.toml to match the version the former command gave. Then try installation again.

On the other hand if your system's default Python **IS newer than 3.8**, install an older one and then prepend the installation command with `[pythoncommand] -m`. So, for instance: `python3.7 -m pip install .` if you have a python3.7 command available.

### No matching distribution found for tensorflow==1.15 (on Linux)

Your Python is too new for Storybro. Follow the instructions under [ERROR: Package 'storybro' requires a different Python](https://github.com/storybro/storybro/wiki/Troubleshooting-Guide/_edit#error-package-storybro-requires-a-different-python).

### Service 'org.kde.klipper' does not exist (only occurs on Linux)

This issue occurs when KDE is installed but not being used. cmd2 checks if klipper exists, and if so, tries to start it, which fails when KDE is not in use. To remedy this issue, you can install xclip with your distro's package manager.