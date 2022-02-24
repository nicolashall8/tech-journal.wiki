* If you have physical access to a Kali machine, for example, you can use this hack to get access to it
* This "hack" is known as **Single User Mode**
1. Reboot Kali
2. Hit Spacebar as it's rebooting
3. Hit `e` when hovering over `Kali GNU/Linux`
4. Scroll down and find the line ending with "quiet splash". It's under the "linux /boot" line.
5. Right after the "quiet splash" line, add the line: `init=/bin/bash`
* This will make Kali boot into a bash command line
6. Press `CTRL X`
7. Kali should now boot into a bash command line as the user `root`
8. Type `mount -rw -o remount /`
* This allows files like /etc/passwd to be edited
9. Type `passwd` to change root password
10. You can type commands (like debugging commands for example)
11. When done, type `sync` & `umount /`
12. `reboot` to go back to normal Kali
