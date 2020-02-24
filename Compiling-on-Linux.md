This is more complicated than the Windows and requires a specially prepared virtual machine. I recommend doing this from a Linux host, but it is also possible via windows.

* VirtualBox: https://www.virtualbox.org/
* SSH/SCP: Usually is installed by default on most linux distros. For windows utilities:
  * Putty (SSH Terminal): https://www.putty.org/
  * WinSCP (SCP Utility): https://winscp.net/eng/download.php
  * Git: The git installer on windows comes with a bash terminal and also has SSH software.
* This VM image: (TODO LINK)

## Starting VM

After downloading the `.ova` file, run VirtualBox and import the file.

![image](https://user-images.githubusercontent.com/1215746/75142904-57025100-56f4-11ea-890a-a9e420bf019c.png)

The network adapter or other properties can also be adjusted after import.

![image](https://user-images.githubusercontent.com/1215746/75143002-80bb7800-56f4-11ea-8160-77d758894e00.png)

If everything went ok, than you should see a new machine pop up with a red hat for an icon.

![image](https://user-images.githubusercontent.com/1215746/75143073-a779ae80-56f4-11ea-91a4-4e346fef24e1.png)

To be able to SSH to the machine later, change the networking options of the machine to 'Bridged' mode and select which networking interface to use. Than, just start up the machine. You should see a green CentOS screen. You can hit enter or wait.

![image](https://user-images.githubusercontent.com/1215746/75143271-05a69180-56f5-11ea-87b8-f1abcb5f487c.png)

Once prompted, the username is root and the password is password. 

## SSH

You can work via the virtualbox window, or to make it easier to fetch the source connect to the machine via `ssh`. To get the IP address of the machine, login with root and type `ip addr`.

![image](https://user-images.githubusercontent.com/1215746/75143429-51593b00-56f5-11ea-848e-0aecbfefc26c.png)

If your cursor is stuck in the window, press right ctrl to unfocus the mouse. 

Chances are if you can SSH to it than it can probably reach the internet, but it doesn't hurt to do a quick test. Type `ping -c 3 www.google.com`.

![image](https://user-images.githubusercontent.com/1215746/75143523-72ba2700-56f5-11ea-8de4-1aba7e813a50.png)

You can type `ls` to view files. By default the source is not packaged with the virtual machine. The files in the `packages` folder are dependencies needed to compile or edit the code.

![image](https://user-images.githubusercontent.com/1215746/75143681-c593de80-56f5-11ea-9f13-d4aab2e03365.png)

You can logout by typing `exit` and minimize the window. To connect to the virtual machine from your computer, type in the following command: `ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc root@<IP_OF_VM>`

![image](https://user-images.githubusercontent.com/1215746/75143958-58cd1400-56f6-11ea-8d85-62bd89379685.png)

## Fetching the source

