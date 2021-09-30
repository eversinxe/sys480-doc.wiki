## AD Setup 

The requirements for this lab are: 

- Create a sysprepped windows server 19 baseline
- Using your new baseline (make sure you have that Base snapshot), start it up and
    - Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially
    - Do remember to rename the computer before installing the forest.
    - Complete configuration using powershell/ssh from xubuntu-wan
        - Document all commands in your tech journal!
    - install adds (yourname.local)
    - install dns
        - create A and PTR entries for vcenter.yourname.local at 10.0.17.3
    - enable remote desktop via powershell
    - install dhcp services
        - this is a good reference
        - create a dhcp scope from 10.0.17.101-150
        - router should be 10.0.17.2
        - dns server should be 10.0.17.4
    - make sure to create a named domain admin (yourname-adm.yourlastname.local)


## Configuring Windows Server 2016

- Create a new VM that is the windows server on ISOS
- Boot up the VM and set it up until you get to password part
    - When you get to password part, we are not going to set an Admin pass so do CNTRL + SHIFT + F3
    - This restarts the system
- When at home screen - open up Powershell
- Type sconfig and change update settings to manual
- Change the date and time
- Install VMWare tools
- Download SSH tools
    - Go into settings -> Apps -> manage optional features -> add feature -> openSSH
- Start the service 

    `$ Start-Service sshd`

- Command to make sshd start up automatically:

    `Set-Service -Name sshd -StartupType Automatic`

- Changes the Registry value:

    `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" Name ConsolePrompting -Value $true`

- Command to make the Powershell ID the default shell: 

    `Net-ItemProperty -Path HKLM:\Software\OpenSSH -Name DEfaultShell -Value "c:\Windows\System32\WindowsPowershell\v1.0\powershell.exe`" -PropertyType String -Force

- Do a disk cleanup and select all of the options


## Installation of ADDS, DNS, and DHCP

- on server19 configure the IP address and hostname and install the features of ADDS, DNS, and DHCP




