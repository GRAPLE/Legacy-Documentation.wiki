### Software Download 
1. Go to [http://research.cs.wisc.edu/htcondor/downloads/](http://research.cs.wisc.edu/htcondor/downloads/), and download stable version 8.0.6-225363. 

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-1.png)

1. Check the file '**condor-8.0.6-225363-Windows-x86.msi**'. 

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-2.png)
1. Scroll down and fill out the required form and then click the '**Submit Download Request**' Button.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-3.png)
   * check the “**I have read and agreed to the license agreement for HTCondor 8.0.6.**”
   * Input your _name_, _email_, _organization name_, and _organization URL_.
   * May want to check subscription options
1. Click the link to download the installation file. 

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-4.png)
   * If it is successfully downloaded, you can find it in your ‘**Download**’ folder.
   * Else If the 404 page is appeared, it means that there is a problem in the HTCondor server side so please try again few minutes or hours later.
   * Else, please contact your IT staff to figure out a problem. 

***
### HTCondor Installation through Installation Wizard
1. Find the downloaded installation file ‘**condor-8.0.6-225363-Windows-x86l.msi**’ in your ‘**Download**’ folder and double-click  the file.
   * Depending on your computer setting, a ‘security warning dialog’ window may be popped up as follows and click the ‘**Run**’ Button. 

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-5.png)
1. When a setup wizard launches as below, click ‘**Next**’ button.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-6.png)
1. Read the ‘**End-User License Agreement**’ and check the ‘**I accept the terms in the License Agreement**’ box. Then click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-7.png)
1. Select the ‘**Join an existing HTCondor Pool**’ option and enter the ‘**10.254.0.1**’ in the ‘**Hostname of Central Manager**’ input box and then click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-8.png)
1. Check ‘**Submit jobs to HTCondor Pool**’ and select the ‘**Always run jobs and never suspend them**’ option, and then click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-9.png)
1. Enter ‘**ipop**’ in  the ‘**Accounting Domain**’ box then click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-10.png)
1. You can skip this step. There is no need to enter a value here.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-11.png)
1. The setup wizard automatically detects Java Virtual Machine (VM) Path. 

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-12.png)
   * If not, it means that JVM is not installed in your computer. At this time, Java is not required so you can safely proceed with this field blank. If you desire Java as part of your installation, please click the ‘**Cancel**’ button and install a JVM through the following link, [https://www.java.com/en/download/](https://www.java.com/en/download/). You will then need to restart the installation.
   * After installing the VM, click ‘**Next**’.

1. Leave the default ‘\*’ value in the ‘**Host with Read access**’ text box, and enter ‘\*’ into the ‘**Host with Write access**’ text box. Enter ‘**$(IP_ADDRESS)**’ into the ‘**The Host with Administrator access**’ text box and then click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-13.png)
1. Choose ‘**No**’ for the question ‘**Enable VM Universe**’ and click ‘**Next**’.

     ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-14.png)
1. Choose ‘**No**’ for the question ‘**Enable HDFS Support**’ and click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-15.png)
1. Set a destination folder. The default folder is ‘**c:\condor\**’ or ‘**c:\Program Files\condor\**’ but you can change it into any folder you want. Click ‘**Next**’.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-16.png)
1. Click ‘**Install**’ Button.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-17.png)
1. The setup wizard installs a HTCondor software in your machine so please wait a few minutes. When the installation is completed, it goes to next step automatically.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-18.png)
1. Click ‘**Finish**’ Button to exist the Setup Wizard.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-19.png)
1. After installation, you have to restart your computer.

    ![]( https://raw.githubusercontent.com/GRAPLE/documentation/master/condor-win-20.png)
   
   * Before you restart, edit your c:\\condor\\condor_config file with the following values. If any line is preceded with an hash sign ‘**#**’, remove it.  
   ```
PRIVATE_NETWORK_NAME = ipop
PRIVATE_NETWORK_INTERFACE = $(NETWORK_INTERFACE)
NO_DNS = True
DEFAULT_DOMAIN_NAME = ipop
 ```
   * The field _NETWORK_INTERFACE_ needs to be set to the IP address of the IPOP interface. The IP address can be found in the IPOP configuration file you received in the _"ipv4"_ line. You will update your config with an entry similar to what is indicated below. You will have to replace the _x_ with the actual number you have been assigned. 
 ```
NETWORK_INTERFACE = 10.254.0.x 
 ```
   * Finally, if you have unsaved programs such as _Word_, _Excel_, or _research programs_, you should save it before restarting your machine. 
   * When ready, click ‘**Yes**’ to restart your computer.