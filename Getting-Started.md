Here's how we suggest you set up your environment (this will be different for different operating systems):

### Mac OS

### Windows
If you're using windows we recommend you use windows subsystem on linux (WSL).
Here's how to install it:
1. enable [developer mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development#accessing-settings-for-developers)
2. follow this [guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
3. open bash on WSL and get it set up (with a username and password)
4. enter the command `sudo apt install build-essential` and put in the new password you just set up 
5. get a text editor of some kind, we suggest [atom](https://atom.io/) but you can use whatever works for you.
6. Think of a place that you want to keep all of your rocket stuff on your computer, we recommend a folder called `rocket` in your documents folder. Make that folder.
7. in your terminal type `cd /mnt/c/Users/<your_username>/Documents/rocket` and press enter to see if that works
8. in your terminal in bash, type `nano ~/.bash_aliases` and add a line to that file that says `alias rocket='<that command that you did that just worked>'`
9. now if you type `cd ~` then `source ~/.bashrc` and then `rocket` you should automatically move to that rocket folder. you can check that it worked by typing `pwd` and seeing what folder you're in 
 
### Linux
1. open terminal and enter the command `sudo apt install build-essential`
2. get a text editor of some kind, we suggest [atom](https://atom.io/) but you can use whatever works for you. 
3. Think of a place that you want to keep all of your rocket stuff on your computer, we recommend a folder called `rocket` in your documents folder. Make that folder.

