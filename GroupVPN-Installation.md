_!! Will be updated with actual configuration soon!!_


***

### Preparation: Installation of dependencies

1. Install [MS Visual C++ Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=5555)

1. Install [Python 2.7 for Windows](http://www.python.org/ftp/python/2.7.5/python-2.7.5.msi).

2. Install [tap-installer from OpenVPN](http://swupdate.openvpn.org/community/releases/tap-windows-9.9.2_3.exe).

3. Rename the newly installed tap-device to '**ipop**'.

    ![](https://raw.githubusercontent.com/GRAPLE/documentation/master/svpn-win-1.jpg)
    
    ![](https://raw.githubusercontent.com/GRAPLE/documentation/master/svpn-win-2.jpg)


***
    
### Install GroupVPN

1. [Download GroupVPN for Windows](http://goo.gl/t7HxnU).

2. Extract '**ipop-14.01.1-x86_32_win7**'.

3. You need a proper configuration file to join the GRAPLE IPOP overlay. To obtain this configuration file, please send an email to Ken Subratie (kcratie at gmail.com). Please include in your email your name, affiliation, and the number of computers you are going to connect to the GRAPLE resource pool.

4. Wait to receive your configuration file by email before you proceed to the next step. 

5. Copy the configuration file to the folder you extracted IPOP in step 2.
    
6. Right-click on '**setup-interface.bat**' file, and click on '**Run as administrator**'.

    ![](https://raw.githubusercontent.com/GRAPLE/documentation/master/svpn-win-3.jpg)
    

***

### Run GroupVPN

1. Double-click on '**start_gvpn.bat**' file whenever you want to run GroupVPN and then two command shell windows will show up showing that it is running.

    ![](https://raw.githubusercontent.com/GRAPLE/documentation/master/svpn-win-6.jpg)
    * _fpr_ is the X509 fingerprint of the local user
    * _ip4_ is the IPv4 address of the local user
    * _ip6_ is the IPv6 address of the local user
    * _uid_ is the uid of the local user
    * _type_ means this is a local state message

    ![](https://raw.githubusercontent.com/GRAPLE/documentation/master/svpn-win-7.jpg)
    
    The last 5 lines are the most important lines because they show the node connecting to XMPP server and becoming ONLINE. If you do not see this message, that means that you have not properly connected.

2. Verify connectivity by pinging the Condor Central Manager.

    Once you have successfully connected to IPoP network, the condor central manager is reachable at IP address 10.254.0.1. Open a console window by running the cmd.exe executable. Enter the command "ping 10.254.0.1" and press the return key. The output should indicate if the host is reachable and the time taken to contact it.
***

### Close GroupVPN software
1. Close two shell windows.