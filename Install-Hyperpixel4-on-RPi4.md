You need to manually install the file to operate your display.

Make sure you read through [this issue](https://github.com/pimoroni/hyperpixel4/issues/95) before you begin.

First clone the right branch of the repo. In my case its `pi4`:
```
git clone https://github.com/pimoroni/hyperpixel4 -b pi4
```
Make sure you have python and some dependencies installed. In case of my Ubuntu 21.04, I needed to install it manually:
```
sudo apt install python3 python-is-python3 python3-rpi.gpio rpi.gpio-common
```
Then run the install script:
```
cd hyperpixel4
sudo ./install.sh
```
Then I was faced with a warning and the display was not working:
```
Warning: unable to copy hyperpixel4.dtbo to /boot/overlays
```
To fix it, I tried to copy the overlay manually to:
```
sudo cp dist/hyperpixel4.dtbo /boot/firmware/overlays/
```