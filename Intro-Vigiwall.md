
Hardware Comptability List
For a VigiWall you need :

A 2GB flash disk (Compact Flash, USB stick, mSATA flash module, etc.).
A minimum of 512MB RAM
All hardware supported by FreeBSD 10.3 are supported by VigiWall.

Filename convention
The VigiWall images use the following filename convention : vigiwall-[platform-]arch-[console-]-version[upgrade].img.xz

The optional value platform can be :

net5501 : for Soekris net5501
net6501 : for Soekris net6501
vmware : for virtualization platforms (VMWare, Oracle VirtualBox, ...). This is an OVA template
empty for generic images
The value arch can be :

i386 : for i486, i586 and i686 CPU
amd64 : for all x86-64 CPU (amd64 or intel 64)
The optional value console can be :

serial : for serial console images

vga : for standard console images

upgrade : To be used for upgrading VigiWall. This image contain only one system partition.

Examples :

vigiwall-net6501-amd64-1.1.img.xz : Full 1.1 image for Soekris net6501
vigiwall-vmware-amd64upgrade-1.1.img.xz : Upgrade 1.1 image for 64 bits virtual machines
vigiwall-amd-vga-1.2.img.xz : Full 1.2 image for generic amd64 with standard console
vigiwall-amd-serial-1.2.img.xz : Full 1.2 image for generic amd64 with serial console (115200 bauds)
Installation
To a flash media (CF/USB)
Windows users
Here are the 2 steps for writing the image to a CF/USB removable media:

Decompress the VigiWall image file using for example 7-Zip : You need to obtain a file with .img extension.
Use Image Writer for Windows for writing the image file .img (and not the file with .xz extension) on your CF/USB connected to your PC.
BSD or Linux users
Connect your Compact Flash or USB disk and write down the device name (can be sd4 for an usb key under Linux or da0 under FreeBSD as exemple).

Then unzip the file and byte copy it to your drive (Warning: Double check that you had choosen the good destination disk!!!):

user@unixmachine% xzcat vigiwall-net6501-amd64-1.1.img.xz | dd of=/dev/sd4 bs=256k
You can boot from this media now.

As an alternative solution, if you can boot on a CD or an USB key, you can use mfsBSD images and do a remote installation this way, for example here for a vgw1700 appliance :

root@mfsbsd:~ # fetch -o - http://vigiwall.vigilan.fr/1.2/vgw1700-1.2.img.xz | unxz | dd of=/dev/ada0 bs=256k
Note: mfsBSD serial console is 9600bps.

VirtualBox
A near oneclick operation. In the File menu, select Import Appliance. Make any adjustments you want to the displayed settings (you can also change the settings later) and click Import. The Appliance Import Wizard is closed and after a few moments, the imported virtual machine is listed in Oracle VM VirtualBox Manager.

The VigiWall OVA images can be found here.

Quick start
Login as root with vigiwall password.

Serial port console parameters on Soekris images are : 19200,8,N,1,MODEM.

Upgrading
Choose the right upgrade image and do a http upgrade, for example to upgrade to 1.1 version, a 64 bits virtual VigiWall, do :

admin1@vigiwall% fetch -o - http://vigiwall.vigilan.fr/1.1/vigiwall-vmware-amd64upgrade-1.1.img.xz | unxz | sudo sh /root/update
System Management
Save configuration
All modifications in configuration files done into /etc and /usr/local/etc need to be saved with writemem command. (/etc and /usr/local/etc is a ram disk).

Save databases and logs
If you need var/db and var/log directories to be restored after a reboot, you can use the writedata command that copy them into /data slice.

Logs centralization
We use filterlog from the pfSense project and syslog to centralize PF events to ELK. filterlog converts pcap to csv and syslog sends events to a logstash daemon to build nice kibana dashboards.

To do that :

VigiLan logstash daemons are configured to listen for pf events on udp/51400 and filterlog sends local0.info syslog messages. If 192.168.49.240 is your logstash IP address, add this to /etc/syslog.conf :
# pflog
local0.info                                     @192.168.49.240:51400
Then restart syslogd :
admin1@vigiwall% sudo service syslogd restart
Enable filterlog daemon :
admin1@vigiwall% sudo sysrc filterlog_enable="YES"
And then start filterlog daemon :
admin1@vigiwall% sudo service filterlog start
Going further
Expand the data slice
Here's an example showing how to do that :

admin1@vigiwall% sudo gpart show ada0
=>      1  7835183  ada0  MBR  (3.8G)
        1       31        - free -  (15k)
       32  1949664     1  freebsd  [active]  (952M)
  1949696       32        - free -  (16k)
  1949728  1949664     2  freebsd  (952M)
  3899392    32768     3  freebsd  (16M)
  3932160   262144     4  freebsd  (128M)
  4194304  3640880        - free -  (1.8G)

admin1@vigiwall% sudo gpart resize -i 4 ada0
ada0s4 resized

admin1@vigiwall% sudo gpart show ada0
=>      1  7835183  ada0  MBR  (3.8G)
        1       31        - free -  (15k)
       32  1949664     1  freebsd  [active]  (952M)
  1949696       32        - free -  (16k)
  1949728  1949664     2  freebsd  (952M)
  3899392    32768     3  freebsd  (16M)
  3932160  3902976     4  freebsd  (1.9G)
  7835136       48        - free -  (24k)

admin1@vigiwall% sudo growfs /dev/ada0s4
.../...
admin1@vigiwall% sudo gpart show ada0
=>      1  7835183  ada0  MBR  (3.8G)
        1       31        - free -  (15k)
       32  1949664     1  freebsd  [active]  (952M)
  1949696       32        - free -  (16k)
  1949728  1949664     2  freebsd  (952M)
  3899392    32768     3  freebsd  (16M)
  3932160  3902976     4  freebsd  (1.9G)
  7835136       48        - free -  (24k)

Improving forwarding speed
Please have a look at BSDRP - FreeBSD forwarding Performance

