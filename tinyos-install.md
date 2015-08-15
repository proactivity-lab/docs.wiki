The following will install TinyOS from [https://github.com/tinyos/tinyos-main/issues/293](https://github.com/tinyos/tinyos-main/issues/293). A newer avrdude is recommended, so don't install avrdude-tinyos and compile it yourself from [https://github.com/marjakm/avrdude](https://github.com/marjakm/avrdude) or use the one that comes with your os if it works for all your MCUs and programmers.
```
sudo add-apt-repository "deb http://tinyos.stanford.edu/tinyos/dists/ubuntu/ natty main"
sudo apt-get update

# Install tinyos, but tell apt to keep current avrdude(or install mainline avrdude instead of avrdude-tinyos)
sudo apt-get install avr-libc-tinyos-beta avrdude

# Optionally, if you did install avrdude-tinyos, then get rid of it with:
# sudo apt-get remove --purge avrdude-tinyos
# sudo apt-get install avrdude # if asked about conf hit 'Y'

sudo apt-get install tinyos-tools nesc
```