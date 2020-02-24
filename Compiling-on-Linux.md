This is more complicated than the Windows and requires a specially prepared virtual machine. I recommend doing this from a Linux host, but it is also possible via windows.

* VirtualBox: https://www.virtualbox.org/
* SSH/SCP: Usually is installed by default on most linux distros. For windows utilities:
  * Putty (SSH Terminal): https://www.putty.org/
  * WinSCP (SCP Utility): https://winscp.net/eng/download.php
  * Git: The git installer on windows comes with a bash terminal and also has SSH software.
* This VM image: https://mega.nz/#!rt0jhJQT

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

The VM doesn't support modern versions of SSL, so to get around that you need to download the ZIP from a computer that does and use `scp` to transfer it over. 

The commands are fetch the source ZIP, copy it over to the VM, and then SSH to the machine. 

```
wget https://github.com/Digital-Paintball/dpb_goldsource/archive/master.zip 
scp -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc master.zip root@<IP_OF_VM>:~/
ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc root@<IP_OF_VM>
```

![image](https://user-images.githubusercontent.com/1215746/75145513-5fa95600-56f9-11ea-92a6-8b495c78d97b.png)

And now `unzip master.zip` to unzip the source. You'll see something like:

```
[root@localhost root]# unzip master.zip 
Archive:  master.zip
afe1f1835aa737036b9e59b05f67da17af13d961
   creating: dpb_goldsource-master/
  inflating: dpb_goldsource-master/.gitignore  
  inflating: dpb_goldsource-master/LICENSE.md  
  inflating: dpb_goldsource-master/README.md  
   creating: dpb_goldsource-master/cl_dll/
  inflating: dpb_goldsource-master/cl_dll/GameStudioModelRenderer.cpp  
  inflating: dpb_goldsource-master/cl_dll/GameStudioModelRenderer.h  
  inflating: dpb_goldsource-master/cl_dll/Makefile  
  inflating: dpb_goldsource-master/cl_dll/Makefile.bak  
  inflating: dpb_goldsource-master/cl_dll/StudioModelRenderer.cpp  
  inflating: dpb_goldsource-master/cl_dll/StudioModelRenderer.h  
  ...
```

## Compiling

Change directory by typing `cd dpb_goldsource-master/dlls`. 

![image](https://user-images.githubusercontent.com/1215746/75150331-6f7a6780-5704-11ea-991b-60ef53c3710c.png)

Then run `bash build.sh`.

![image](https://user-images.githubusercontent.com/1215746/75150402-933dad80-5704-11ea-8bae-03693c51de25.png)

If there were no errors, you can inspect the library using `readelf pb_i686.so`

```
[root@localhost dlls]# readelf -h pb_i686.so 
ELF Header:
  Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF32
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              DYN (Shared object file)
  Machine:                           Intel 80386
  Version:                           0x1
  Entry point address:               0x29390
  Start of program headers:          52 (bytes into file)
  Start of section headers:          784148 (bytes into file)
  Flags:                             0x0
  Size of this header:               52 (bytes)
  Size of program headers:           32 (bytes)
  Number of program headers:         3
  Size of section headers:           40 (bytes)
  Number of section headers:         26
  Section header string table index: 25
```

## Fetching pb_i686.so

You can use `scp` to download the file from the virtual machine.

```
scp -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc root@<IP_OF_VM>:~/dpb_goldsource-master/dlls/pb_i686.so .
```

And thats it. Copy the binary to `dpb/dlls` and make sure `liblist.gam` has the property `gamedll_linux` set to the name of the library, for example `pb_i686.so`. 
