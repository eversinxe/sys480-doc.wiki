# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones


## Milestone 4.1

### Vsphere configuration

- go to menu and scroll down to single sign on --> configuration 
- Go to Active Directory domain tab
- Join active directory domain
    - Domain: jacob.local
    - username: user of windows server
    - join
    - reboot

### Vpshere Management logon 

- vcenter.jacob.local:5480

### Vsphere configuration (continued) 

- go to menu and scroll down to single sign on --> configuration
- go to identity sources tab 
![image](https://user-images.githubusercontent.com/45649109/136415282-c39df704-1fdf-4999-99bc-11b5cc82ef93.png)
- go to menu and scroll down to single sign on --> users and groups
- go to groups tab
- select administrators
- select add member 
- search for Domain Admins
- Choose and save
![image](https://user-images.githubusercontent.com/45649109/136415653-52aae028-251e-45b0-9f16-bc8b77f4223f.png)


## Milestone 4.2

### Licensing Vcenter and EsXi

- Right click on vcenter.jacob.local --> Assign license
- New license and paste license key
![image](https://user-images.githubusercontent.com/45649109/136420043-68ddcbd3-a55c-42c4-afec-f2d3a9e5585f.png)
- right click on super13.cyber.local --> assign license
- New license and paste license key
![image](https://user-images.githubusercontent.com/45649109/136420680-74dd2a50-dcd2-4102-be34-753c8486f807.png)
- Now fully licensed


## Milestone 4.3

### Create new base image for centos 7

- go into datstore and add the centos7 iso
- create new virtual machine 
- do the works and configure
![image](https://user-images.githubusercontent.com/45649109/136496946-ad08cd6a-a417-47f3-b359-7be5c7dd5028.png)
- turn on and go to software selection 
- click on infrastructure server
- begin installation
- set password and create user (deployer)

### after install

- log in with credentials 
- go into nmtui and click _automatically connect_
- restart network
- update

    `yum update -y`

- clean up yum cache 

    `yum clean all`

- vmware is already configured 

    `sys-unconfig`

### configure centos7 (continued)

- change CD/DVD drive to host device
- take snapshot


# milestone 4.4

### install powershell via snap

- run the following command to download powershell:

    `sudo snap install powershell --classic`

- launch powershell

    `pwsh`

- get the version table 
![image](https://user-images.githubusercontent.com/45649109/136493241-243889c3-9f81-45ee-9296-3256d565e235.png)

- Install powerCLI and check

    `Install-Module VMware.PowerCLI -Scope CurrentUser`
   
    `Get-Module VMware.PowerCLI -ListAvailable`

- Do the certificate authority and set it to ignore: 

    `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`

- Connect to vcenter

    `Connect-VIServer -Server vcenter.jacob.local`

    - log in with windows server credentials

- Basic command to show vms

    `Get-VM`

### Create new folder

- go to datacenter and right click --> new vm and template folder
- move centos7 vm to this folder

### configure new base vm 

- Type the following command to copy centos7 vm:

    `$base_vm = Get-VM -Name centos7.2009.base`

    `$base_vm`

### create snapshot of new vm

    `$snapshot = Get-Snapshot -VM $base_vm -Name "Base"`

    `$snapshot`

### create vmhost

    `$vmhost = Get-VMHost -Name super13.cyber.local`

    `$vmhost`

### add it to the datastore

    `$vmhost | Get-Datastore`

### datastore commands

    `$dstore = Get-Datastore datastore1-super1`

    `$dstore`

### create new cloned vm 

    `$newvm = New-VM -Name "fog" $base_vm -LinkedClone -Reference $snapshot -VMHost $vmhost -Datastore $dstore`

### get the new vm 

    `Get-VM -Name fog`

### change network adapter

    `$newvm | Get-NetworkAdapter`

    `$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false`

### start vm 

    `$newvm | Start-VM`

### log into fog with the newly configured network

![image](https://user-images.githubusercontent.com/45649109/136500032-17adda0f-fd1a-4753-b3d6-712b2fa469dd.png)

### milestone 4 video

https://user-images.githubusercontent.com/45649109/136501564-2d10bc2d-989b-4e2f-956e-75c436e10aec.mp4



