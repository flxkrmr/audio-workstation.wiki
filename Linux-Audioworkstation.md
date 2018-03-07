## Ardour

* download from ardour.com
* ``sudo chmod 774 Ardour-5.12.0-x86_64.run``
* ``./Ardour-5.12.0-x86_64.run``

## Plugins

* ``sudo apt install calf-plugins``
* ``sudo apt install invada-studio-plugins-lv2``

### IR Convolution Reverb
* ``sudo apt install libsndfile-dev libsamplerate-dev libzita-convolver-dev libslv2-dev``
* ``cd /tmp``
* ``git clone git@github.com:Anchakor/ir.lv2.git``
* ``cd ir.lv2``
* ``make``
* ``sudo make install``