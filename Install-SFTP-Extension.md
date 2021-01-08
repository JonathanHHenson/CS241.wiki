## Install SFTP Extension

1. Go to the extensions tab and search for "sftp"
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/SFTPExtension.png)
1. Click on the first result and hit install
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/InstallExtension.png)
1. Go to the project explorer tab, and click open folder. Make sure to open an empty folder on your computer
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/OpenFolder.png)
1. Navigate to View -> Command Palette...
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/CommandPallet.png)
1. Type "SFTP: Config" into the text field
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/SearchConfig.png)
1. Edit the config to look like mine. Change the host, port, username, password and remotePath. The port must be 215. You may use any host in the range 157.201.194.201-210
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/EditConfig.png)
1. Save the config file
1. Go to the SFTP Explorer. Then click on "BYU Linux Cloud" to expand it. 
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/StartConnection.png)
1. Enter your password into the password prompt
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/LoginSFTP.png)

## Open SSH Terminal

1. Go to the SFTP Explorer. Right click on "BYU Linux Cloud" and select "Open SSH in Terminal"
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/OpenSSH.png)
1. The Terminal is now open. Type your password in the terminal to login
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/LoginSSH.png)
1. You can use the Terminal to type in the commands you need to run, such as python3, testBed and submit.

## Edit Files

1. Before you can edit files, you need to download it locally. Do this by right-clicking on the file and selecting "Edit in Local"
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/EditLocal.png)
1. Now go to the project explorer and you can view and edit the files you have downloaded there.
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/AccessLocal.png)
1. Any files you edit will automatically be synced to the Linux Server

## Create Files

Any files you create in the project explorer will automatically be uploaded and synced to the Linux Server.

## Deleting Files

1. Delete the file from the project explorer
1. Navigate to the SFTP Explorer. Right click on the file you want to delete, then select "Delete"
![](https://raw.githubusercontent.com/JonathanHHenson/CS241/main/InstallSFTP/DeleteFile.png)
