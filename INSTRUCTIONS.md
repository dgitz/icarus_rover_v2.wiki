# Format SD Card
1. run: df -h.  See what devices are present
1. Insert SD Card
1. run: df -h again.  Note the new devices (/dev/sdc1, /dev/sdc2)
1. run: sudo umount for each new device. (sudo umount /dev/sdc1, sudo umount /dev/sdc2)
1. run: sudo dd bs=1M if=/dev/zero of=/dev/sdc (leave off the number at the end to format the entire card)
1. run: sync

# Check status of dd
1. run: pgrep -l '^dd$'. Note the pid given.
1. run : sudo watch -n30 kill -USR1 "pid".  ("pid" is the value noted previously.)

# Copy sd card image to desktop
1. run: df -h.  See what devices are present
1. Insert SD Card
1. run: df -h again.  Note the new devices (/dev/sdc1, /dev/sdc2)
1. run: sudo dd bs=1M if=/dev/sdc of=image_name.img (where /dev/sdc is the name of the device)
1. run: sync

