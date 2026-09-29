# Installing a Linux Distribution with Calamares
 
## 1. Flash the ISO to an 8 GB USB Drive
1. Download the ISO file.
2. Insert your 8 GB (or larger) USB flash drive.
3. Open a flashing tool such as:
- Rufus (Windows)
- balenaEtcher
- Ventoy
4. Select the ISO file.
5. Select the USB drive.
6. Click **Start** or **Flash**.
7. Wait for the process to complete.
 
> **Warning:** Flashing the ISO will erase all data on the USB drive.
---
 
## 2. Boot from the USB Drive
1. Connect USB drive to installation device.
2. freshly power on the computer.
3. Open the boot menu (commonly `F12`, `F11`, `Esc`, or `F8`).
4. Select the USB flash drive.
5. Choose the first live boot option.
---
 
## 3. Calamares
1. Wait for the live desktop environment to load.
2. The Calamares installer will start automatically.
---
 
## 4. Complete the Calamares Wizard
### Language
- Select your preferred language.
- Click **Next**.
### Location
- Select your region and time zone.
- Click **Next**.
### Keyboard
- Select your keyboard layout.
- Test typing in the provided text box.
- Click **Next**.
### Partitioning
For a clean install:
- Select **Erase Disk**.
- Confirm the target drive.
- Click **Next**.
> **Warning:** This option removes all existing data on the selected drive.
 
### User Setup
Enter:
- Full name
- Computer name (hostname)
- Username
- Password
 
Optionally:
- Enable automatic login.
- Use the same password for the administrator account.
 
Click **Next**.
 
### Summary
- Review the installation settings.
- Click **Install**.
### Install
- Wait for the installation to finish.
- Do not remove the USB drive during installation.
---
 
## 5. Reboot
1. When installation completes, select **Restart Now**.
2. Remove the USB drive when prompted.
3. Press **Enter** or allow the system to reboot.
---
 
## 6. First Boot
1. Log in with the account you created.
2. Connect to the network if needed.
3. Update the system.
 
Since Moobian is a Debian-based distribution:
 
```bash
sudo apt update
sudo apt upgrade -y
```
 
Installation is now complete.