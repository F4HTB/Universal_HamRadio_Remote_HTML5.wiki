# **Software installation**

## **Requirements:**

**Base lib:**
```
sudo apt-get install -y git python3 python3-pip python3-libhamlib2 python3-numpy python3-tornado python3-serial python3-pyaudio rtl-sdr
```

**Audio Library:**
```
sudo pip3 install pyalsaaudio pam pyrtlsdr
```

## **Installation:**

Go to base directory. 
You can install in your home directory:
```
cd ~/
```
or in /opt for example:
```
cd /opt
```
Clone the git repo:
(If you are in opt you must be root with 'sudo su' command.
```
git clone https://github.com/F4HTB/Universal_HamRadio_Remote_HTML5.git
```

Go to directory and lunch the software with:
```
cd Universal_HamRadio_Remote_HTML5
./UHRR
```

## **Optional:**

### Move the ssl key and crt:

You can move cert files in boot partition if you need to replace it easyly in your image:
(remember to change the path in UHRR.conf as /boot/UHRH.crt and /boot/UHRH.key
```
sudo cp UHRH.crt /boot/UHRH.crt
sudo cp UHRH.key /boot/UHRH.key
```

### Use last hamlib:
The packages in official repositories are sometimes obsolete and it is necessary to use the latest version:

```
sudo apt-get autoremove --purge python3-libhamlib2
sudo apt-get install autoconf automake libtool swig
cd /tmp
git clone https://github.com/Hamlib/Hamlib
cd Hamlib
./bootstrap
./configure --with-python-binding PYTHON=$(which python3)
make
sudo make install
cd bindings
make
sudo make install

```
And finally now run with:
```
PYTHONPATH=/usr/local/lib/python3.7/site-packages:$PYTHONPATH ./UHRR
```



