# It's time to Breaking into Kali
1. First I restarted a Kali box
1. And then I pressed the space key 
1. Now I hit the e key
1. I went to the line that starts with Linux /boot/vmlinuz at the end of the line after quiet splash I added the following: `single init=/bin/bash`
1. Last but not least I did control x
1. Finally I went to the root prompt to do the following:
```
mount -rw -o remount /
passwd
df -h
sync
umount /
```