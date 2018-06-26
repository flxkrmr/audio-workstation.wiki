## System
#### Partition Discs:
* 200 mB for efi/uefi
* 8 GB for swap
* part rest for systems (I did 70 GB for std ubuntu and the rest for the audio ubuntu)
* install ubuntu 14.04 lts on all systems

### Grub customizer
```bash
sudo add-apt-repository ppa:danielrichter2007/grub-customizer
sudo apt-get update
sudo apt-get install grub-customizer
```
### Jack + a2jmidid
```bash
sudo apt-get install linux-lowlatency
sudo apt-get install jackd qjackctl #(on the question "enable realtime priorities" answer yes)
sudo apt-get install a2jmidid
```

`a2jmidid -e &` in startup script of jack

dont forget to unmute the sound card channels with alsamixer

### Manually install nvidia driver
* download lastest long lived branch of Linux x86_64/... from http://www.nvidia.com/object/unix.html
* alter this line in /etc/default/grub `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"`
* execute:
```bash
sudo update-grub
reboot
```
* press ctrl+alt+f1
* login
* cd to NVIDIA script
* execute:
```bash
sudo su
service lightdm stop
chmod +x NVIDIA*
sh NVIDIA*
reboot
```

## Ardour

* download from ardour.com
* `sudo chmod 774 Ardour-5.12.0-x86_64.run`
* `./Ardour-5.12.0-x86_64.run`

## Plugins

* `sudo apt install calf-plugins`
* `sudo apt install invada-studio-plugins-lv2`

### IR Convolution Reverb
```bash
sudo apt install build-essential git libgtk2.0-dev libsndfile1-dev libsamplerate-dev libzita-convolver-dev lv2-dev
cd /tmp
git clone https://github.com/tomszilagyi/ir.lv2.git
cd ir.lv2
make
sudo make install
```

### Manual LV2 Install (test this!)
```bash
mkdir -p /usr/lib/lv2/ir.lv2
cp ir.so ir_gui.so ir.ttl manifest.ttl /usr/lib/lv2/ir.lv2
``
With this: https://github.com/x42/meters.lv2