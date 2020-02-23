## Visual Studio 2019

Start by downloading Visual Studio 2019. The free version is "Community". You'll need to register an account with Microsoft to get a license. 

https://visualstudio.microsoft.com/vs/

![vswebsite](https://user-images.githubusercontent.com/1215746/75112942-4c3eb200-5649-11ea-9550-055fc01412de.png)

![vscommunity](https://user-images.githubusercontent.com/1215746/75112988-b7888400-5649-11ea-92e5-99caf456c4af.png)

## Git

You can fetch the source and any updates published via git. If you don't want to install git you can also download a ZIP archive of the repository. If you want to follow updates, you'll have to manually update the repository.

Click the green "Clone or Download" button, and then "Download ZIP".

![repodownload](https://user-images.githubusercontent.com/1215746/75113035-1a7a1b00-564a-11ea-98ce-c9af5cb852d4.png)

Via git, just clone the repository.

![clonerepo](https://user-images.githubusercontent.com/1215746/75113086-983e2680-564a-11ea-8bec-292db1a16869.png)

Git can be downloaded via https://git-scm.com/ and includes a graphical interface if you don't want to use the command line.

## Compiling

There are two parts to a Half-Life mod. There is a project for `cl_dll`, which is client side code. There is another project called `hl` which is server side code. There is a Visual Studio solution in the root directory called dpb.sln.

![opensolu](https://user-images.githubusercontent.com/1215746/75113143-5e215480-564b-11ea-8b2b-d6160d7fab20.png)

If you have Visual Studio installed it should open and look something like the image below.

![vseditor](https://user-images.githubusercontent.com/1215746/75113187-cff99e00-564b-11ea-80ef-6062e021d4b6.png)

If you just want to create the library for a live server or client, first change the configuration to Release.

![setrel](https://user-images.githubusercontent.com/1215746/75113199-f9b2c500-564b-11ea-8180-e3606b0429c2.png)

Select "Build" from the top menu, and then "Build Solution".

![buildsol](https://user-images.githubusercontent.com/1215746/75113223-32eb3500-564c-11ea-924f-c572e2967baf.png)

You can ignore the mountain of warnings. If everything goes ok, you'll see "2 succeeded". 

![builddone](https://user-images.githubusercontent.com/1215746/75113268-937a7200-564c-11ea-9003-d4d92aab0fd2.PNG)

The two .DLL files will be in a folder `build/release`. `client.dll` gets copied to `Half-life/dpb/cl_dlls/client.dll`, and `pb.dll` to `Half-Life/dpb/dlls/pb.dll`. 

If you are doing this often, you can set two environment variables `DPB_CLIENT_OUTPUT_DIR` and `DPB_SERVER_OUTPUT_DIR`. There is a batch script `copy_dlls <configuration>` which will copy the .DLLs to the mod directory.