## Milestone 1.2 - Installing ESXi

### log into the super website 

website: 

    - super-ipmi13.cyber.local

credentials:

    - cncs-sysadmin
    - maSentEgINe


### Attach a CD-ROM image

use the following configuration:

    - Share Host: rackstation.cyber.local
    - Path to Image: /isos/F21/VMware-VMvisor-Installer-201912001-15160138.x86_64.iso
    - User: 
    - Pass: cyber account

refresh the machine

### After downloading the image

- When the screen shows the F11 key - press it
- Select the UEFI image
- Wait for everything to load
- When text screen shows up hit enter
- F11 to confirm
- Use the smaller drive and hit enter
- Change the configuration (not updating) (install ESXi)

### Booting into ESXi

- If boot order is wrong select F11 and choose boot device
- configure the network 
- change the IP address and set the hostname to super13

### Logging into vmware ESXi

- super13.cyber.local/
- user: root
- pass: Badpassword123!


### Adding isos

- when in vmware ESXi go to storage container
- (when I tried to add a second partition I got an error, so I stuck with datastore1)
- Add new folder named isos
- upload 2 isos (vyos and xubuntu)

### Networking on vmware ESXi

- Go to networking tab 
- add a standard switch and name it 480-WAN
- since this is a virtual network, remove the uplink 
- Go to the Port groups tab
- Add a port group named 480-WAN
- Tie it to the 480-WAN switch

### Adding virtual machine

- Right click on the virtual machine tab and create new
- give it a name (in this case 480-f13)
- Change the compatability to ESXi 6.5 due to CPU issues
- Guest OS -> Linux
- Guest OS Version -> Debian GNU/Linux 10(64 bit)

