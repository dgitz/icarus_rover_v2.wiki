# Sync Software and Build
## Sync to Build Server, Build, and deploy config/binaries to Robot
From Dev Computer do:
1. cd ~/
1. ./scripts/syncSoftware.py -s buildserver -d BuildServer1
Open another Terminal and do:
1. ssh robot@BuildServer1
1. cd catkin_ws
1. catkin_make
Open another Terminal and do:
1. ssh robot@BuildServer1
1. cd ~/
1. ./scripts/syncSoftware.py -s all

## Sync config to Robot
From Dev Computer do:
1. cd ~/
1. ./scripts/syncSoftware.py -s all

# SD Card 
## Format SD Card
1. run: df -h.  See what devices are present
1. Insert SD Card
1. run: df -h again.  Note the new devices (/dev/sdc1, /dev/sdc2)
1. run: sudo umount for each new device. (sudo umount /dev/sdc1, sudo umount /dev/sdc2)
1. run: sudo dd bs=1M if=/dev/zero of=/dev/sdc (leave off the number at the end to format the entire card)
1. run: sync

## Check status of dd
1. run: pgrep -l '^dd$'. Note the pid given.
1. run : sudo watch -n30 kill -USR1 "pid".  ("pid" is the value noted previously.)

## Copy sd card image to desktop
1. run: df -h.  See what devices are present
1. Insert SD Card
1. run: df -h again.  Note the new devices (/dev/sdc1, /dev/sdc2)
1. run: sudo dd bs=1M if=/dev/sdc of=image_name.img (where /dev/sdc is the name of the device)
1. run: sync

# NN Training
## Train new images/categories
1. Get a bunch of images (at least 100) of each category and place in /home/robot/config/learning/categories/<x>, where <x> is each category name
2. run: 
```
cd ~/other_packages/tensorflow/tensorflow/examples/ 
python image_retraining/retrain.py --random_crop 5 --random_scale 5 --random_brightness 5 --validation_batch_size -1 --image_dir /home/robot/targets/train/ --model_dir /home/robot/config/ --output_graph=/home/robot/config/output_graph.pb --output_labels=/home/robot/config/output_labels.txt

```
 * This will start with the Inception v3 model and add in these new images/categories

3. run: 
```
tensorboard --logdir /tmp/retrain_logs
```
and open Firefox, and navigate to http://127.0.0.1:6006

# GIT
git ls-files --deleted -z | xargs -0 git rm 