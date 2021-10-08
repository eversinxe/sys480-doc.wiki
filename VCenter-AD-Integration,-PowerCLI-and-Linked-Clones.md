# Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones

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