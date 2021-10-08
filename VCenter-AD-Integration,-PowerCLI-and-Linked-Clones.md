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