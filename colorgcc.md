# ColorGCC installation and setup
ColorGCC installation and setup for avr-gcc.
## Install colorgcc
```
apt-get install colorgcc
```

## Edit /etc/colorgcc/colorgccrc and add:
```
avr-gcc: /usr/bin/avr-gcc
```

## Create symlinks
```
cd /usr/local/bin
sudo ln -s /usr/bin/colorgcc avr-gcc
sudo ln -s /usr/bin/colorgcc gcc
sudo ln -s /usr/bin/colorgcc g++
sudo ln -s /usr/bin/colorgcc c++
sudo ln -s /usr/bin/colorgcc cc
```

# Troubleshooting

## Add the universe repository to your apt sources:
Replace RELEASE with your current Ubuntu release name!
```
sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu RELEASE main universe"
apt-get update
```
