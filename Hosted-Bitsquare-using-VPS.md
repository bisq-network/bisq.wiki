From: https://github.com/bitsquare/bitsquare/issues/511

It's possible to install and view Bitsquare using a Google Compute Engine instance. This is how:

Go to Google compute engine (https://cloud.google.com/compute/) and start an instance using the free trial. One gets $300 credit and 60 days trial period. I used one CPU, 40 GByte of boot disk, and the default value of RAM, 3.75 GB.
I chose Ubuntu 16.04 LTS as the operating system.

How to make a project and start an instance is explained in: https://goo.gl/1Ljy7O which also explains how to install a vnc-server. In short, ssh to your instance, which can be done from the google compute engine (gce) console, then execute the following script:

```
sudo apt-get -y update;
sudo apt-get -y install tightvncserver;
sudo apt-get -y install aptitude tasksel
sudo tasksel install gnome-desktop --new-install;
sudo apt-get -y install gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal;
sudo apt-get -y install ubuntu-desktop;
sudo apt-get -y install gnome-session-fallback;
mkdir .vnc;

echo "#!/bin/sh
[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey -cursor_name left_ptr 
vncconfig -iconic &
x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
x-window-manager &
gnome-session &        
gnome-panel &
gnome-settings-daemon &
metacity &
nautilus &" > .vnc/xstartup;
chmod 755 .vnc/xstartup;

wget https://github.com/bitsquare/bitsquare/releases/download/v0.4.9.8/Bitsquare-64bit-0.4.9.8.deb;
sudo dpkg -i Bitsquare-64bit-0.4.9.8.deb;

```
I call the script install.sh and execute it by 
```
$ bash install.sh
```
install.sh can be in $HOME/bin or for simplicity just under $HOME (your home directory).
Then start vncserver with the command:
```
$ vncserver
```
which will prompt you for two passwords, one for interactive vnc and one for view-only vnc. The start vncserver again using the command:
```
$ vncserver -geometry 1280x1024
```
One then has to open the firewall on the instance which is best explained in: https://goo.gl/1Ljy7O
This is done on the gce console in the web browser. 
You can now login to your VPS desktop using the vncviewer on your local computer, using the IP-adress of your instance followed by the right port (5901), exemplified by 123.45.67.89:5901. There should be a nicely looking desktop in your vncviewer, either interactive or view-only depending on which password you used. I use Jump Desk as a vncviewer, which I bought for about $35 from Apple Store. Bitsquare is found under under the menu Applications/Other and may be opened by clicking it.

I have tried to use vnc on my Android Nexus phone and can interact with Bitsquare also then (using Jump Desktop). It is thus seems possible to trade using a mobile phone.

Older instructions without an installation script are given below:

```
$ sudo apt-get update
$ sudo apt-get install tightvncserver
$ sudo apt-get install aptitude tasksel
$ sudo tasksel install gnome-desktop --new-install
$ sudo apt-get install gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal
$ sudo apt-get install ubuntu-desktop
$ sudo apt-get install gnome-session-fallback
$ vncserver
```

Some of these installations are not given in https://goo.gl/1Ljy7O, but I found them to be either necessary or useful.

The last command will prompt you for a password and the option of having a view only password.

One then has to open the Firewall on the instance which is best explained in: https://goo.gl/1Ljy7O
This is done on the gce console in the web browser. 

After this download a vnc viewer for your local computer. I used https://www.realvnc.com/ and the free trial version.
There is also a Chrome extension for vnc, which seems to work. 
My computer is a MacBook running OS X 10.9.5.

It is necessary to change the .vnc/xstartup file. From your home directory:
```$ cd .vnc```
and then edit xstartup using your favourite editor, e. g. vim.
I use the following script in xstartup:

```
#!/bin/sh
[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey -cursor_name left_ptr 
vncconfig -iconic &
x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
x-window-manager &
gnome-session &        
gnome-panel &
gnome-settings-daemon &
metacity &
nautilus &
```

Having done this you might have to do a reboot:
```$ sudo reboot```

After the instance has rebooted, ssh to it from gce console and start vncserver. If you want you may specify a geometry.

```
$ vncserver 
$ vncserver -geometry 1280x1024
```

and then login using the vncviewer on your local computer. You should now have a nicely looking desktop in your vncviewer, either interactive or view only depending on which password you used. You still have to download Bitsquare and install it.

```
$ wget https://github.com/bitsquare/bitsquare/releases/download/v0.4.8/Bitsquare-64bit-0.4.8.deb
$ sudo dpkg -i Bitsquare-64bit-0.4.8.deb
```

On the vnc-desktop under application/other you should find Bitsquare and be able to start it by selecting it. It resides under ```/opt/Bitsquare```.

I have tried to use vnc on my Android Nexus phone and can interact with Bitsquare also then. It is thus seems possible to trade using a mobile phone.

IMPORTANT  I have found that ssh from the gce console can become nonworking quite easily. I suggest that you find another safer way to access your vps-computer using e. g. login. I have had to redo this installation about six times now due to this serious problem. Even if ssh fails, VNC will tend to work.

UPDATE Aug. 21: A problem I found and could not solve is that cut and paste does not work using RealVNC. I now switched the client to Jump Desktop without any changes to the server that I connect to. This works better and seems to be faster also. Still I have some cut and paste issues. I bought Jump Desktop for about $35 from Apple Store. 