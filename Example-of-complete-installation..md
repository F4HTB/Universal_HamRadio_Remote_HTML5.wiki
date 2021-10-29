# **1.Preparing the SD card**

a.Put your SD card in your reader and plug this into a usb port
![0](https://user-images.githubusercontent.com/18350938/100547540-250fb380-325f-11eb-9f51-1598b67b998f.png)

## **b.Download and install raspberry pi card management software**

Go to https://www.raspberrypi.org/software/
Download and install Raspberry Pi Imager.

c.## **Install the base lite image**
Follow the illustrations to install the base lite image:

![1](https://user-images.githubusercontent.com/18350938/100547502-e5e16280-325e-11eb-86db-ff8dd6f3fc50.png)
![2](https://user-images.githubusercontent.com/18350938/100547511-ef6aca80-325e-11eb-99db-415f0177dd8a.png)
![3](https://user-images.githubusercontent.com/18350938/100547516-f85b9c00-325e-11eb-92a5-ebc16e42d923.png)
![4](https://user-images.githubusercontent.com/18350938/100547517-f8f43280-325e-11eb-8892-adc14a622a53.png)
![5](https://user-images.githubusercontent.com/18350938/100547518-f8f43280-325e-11eb-9a27-a4fa28479141.png)
![6](https://user-images.githubusercontent.com/18350938/100547519-f8f43280-325e-11eb-9398-b48b342218c3.png)
![7](https://user-images.githubusercontent.com/18350938/100547520-f98cc900-325e-11eb-943b-17d924a962c3.png)
![8](https://user-images.githubusercontent.com/18350938/100547522-f98cc900-325e-11eb-9b2e-8a3b31c87560.png)
![9](https://user-images.githubusercontent.com/18350938/100547523-f98cc900-325e-11eb-92e7-8054a75ec864.png)
![9b](https://user-images.githubusercontent.com/18350938/100548239-365abf00-3263-11eb-974e-eb8f6f5d0dd4.png)
![10](https://user-images.githubusercontent.com/18350938/100547610-a1a29200-325f-11eb-9a58-76dcdba7ef6b.png)

## **d.1.ssh activation**

Disconnect and reconnect your usb sd card reader
Go to windows explorer Click on the drive named "boot" In the list of files on the right, right click somewhere in the white. 
Click on "new" then "text document".
Rename it to "ssh" and be sure to remove the ".txt" extensions.

![11](https://user-images.githubusercontent.com/18350938/100547755-5a68d100-3260-11eb-92d7-beb77aa678f0.png)

## **d.2.Optional wifi configuration**

Disconnect and reconnect your usb sd card reader
Go to windows explorer Click on the drive named "boot" In the list of files on the right, right click somewhere in the white. 
Click on "new" then "text document".
Rename it to "wpa_supplicant.conf" and be sure to remove the ".txt" extensions.

edit the file and add your wpa configuration like:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=FR
network={
    ssid="your_wifi_ssid"
    psk="your_wpa_key"
}
```

## **e.Connect the hardware and SD card.**

Insert the sd card into your raspberry pi.
Connect your CAT interface, your sound card.
(Optional) Eventually connect your rtl sdr dongle to have the IF.
Connect your network interface.(The wifi is not recommended because it introduces problems related to itself. If you are good, you can use it anyway)

## **f.Connect in ssh**

Wait a minute or two for the raspberry pi to boot up and perform these power-on routines.
Si vous êtes sous windows, utiliser le logiciel putty:

![12](https://user-images.githubusercontent.com/18350938/100547997-c6980480-3261-11eb-9408-aa9ae23edcc6.png)

If you have a "Putty Security Alert" window click "yes".

A black window will open.
On the line "login as:" put "**pi**"
On the line "pi@raspberrypi.local's password:" put "**raspberry**"
(Warning, it is normal that nothing is displayed on the password line, in fact your password is hidden for discretion)

You should then see this:
![13](https://user-images.githubusercontent.com/18350938/100548073-458d3d00-3262-11eb-9407-88bd17e79e5a.png)

# **2.Software installation**

## **a.Software prérequises installation**

Put the following command lines:(you can copy paste but don't forget to press the enter key at the end to validate the command)

```
sudo apt-get update && sudo apt-get upgrade -y && sudo reboot
```

This first command line will update your installation and restart.
As soon as this is finished, you need to reconnect.
After logging in, then continue with:
```
sudo apt-get install -y git python3 python3-pip python3-numpy python3-tornado python3-serial python3-pyaudio rtl-sdr
sudo pip3 install pyalsaaudio pam pyrtlsdr
sudo apt-get autoremove -y --purge python3-libhamlib2
sudo apt-get install -y autoconf automake libtool swig
cd ~/
git clone https://github.com/Hamlib/Hamlib.git
cd Hamlib/
./bootstrap
./configure --with-python-binding PYTHON=$(which python3)
make all && sudo make install && cd bindings && make && sudo make install && sudo ldconfig
sudo reboot
```
You have to reconnect for the next stage.

## **b.Clone the UHRR repo**

```
cd ~/
git clone https://github.com/F4HTB/Universal_HamRadio_Remote_HTML5.git
```

## **c.Run the code**

```
cd ~/Universal_HamRadio_Remote_HTML5
PYTHONPATH=/usr/local/lib/python3.7/site-packages:$PYTHONPATH ./UHRR
```
