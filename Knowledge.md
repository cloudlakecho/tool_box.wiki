Knowledge 
					Written from January 15, 2019

Summary
Repeated tasks from work 



Table of Contents
Anaconda	2
Virtual Environment	3
Installation	3
Windows	3
PowerShell	4
Linux	5
Linux Server	7
Git	10
Tensorflow	15
Keras	16
Pytorch	17
Boost	17
Unity3D	18
ImageMagick	18
OpenCV	19
ROS	19
Database	20
Cloud Computing	21
AWS	23
Image Processing	24
Signal Processing	26
Geographic Information System	26
GIMP	27
Numpy	27
PCL	27
Word	27
Excel	28
Atom	29
Eclipse	29
Jupyter Notebook	29
Ffmpeg	30
Gstreamer	31
Mathematics	32
Algorithm	32
Networking	32
Hardware	33
Agile Software Development	34


### 1. Anaconda
Version 3.5.2.0 is the last for Python 3.6 (Anaconda3-5.2.0-Linux-x86_64.sh at https://repo.continuum.io/archive/) 

Jupyter Notebook in Anaconda prompt, move to the folder and `> jupyter notebook`  
You may need install "nb_conda" tool to use the virtual environment  
        
`conda env export > environment_root.yml`  
  &emsp; `conda env create -f environment.yml`

Environment

    $ conda create -–name emu python=3.5  
    $ conda install --yes --file requirements.txt  
    $ while read requirement; do conda install --yes $requirement; done < requirements.txt  

  &emsp; Cross OS like from Windows to Linux  
  &emsp; Some on the list need to be removed and this is the way to do  
  &emsp; `conda env export --no-build > enviroment.yaml`  
  &emsp; You may face some error of not able to find tools. In this case you may remove the tool from YAML file manually and try to install again.   

`conda remove` Remove a list of packages from a specified Anaconda environment.    
Environment removal `> conda env remove -n <ENV_NAME>`  

OpenCV  
  &emsp; `> conda install opencv from https://stackoverflow.com/a/27052223/5595995`  

In Linux  
  &emsp; Example executable file location: "/home/ccho/anaconda3/bin/conda"  
  &emsp; `$/home/ccho/anaconda3/bin/conda env list`


### 2. Virtual Environment
`virtualenv -p python .venv`  
  &emsp; Running virtualenv with interpreter python  
  &emsp; Using base prefix 'c:\\programdata\\anaconda3_5_2'  
  &emsp; New python executable in "C:\code\VORGNet\.venv\Scripts\python.exe"  
  &emsp; Installing setuptools, pip, wheel...  
  &emsp; done.

  &emsp; For specific Python version  
  &emsp; `virtualenv --python=python<version> .venv`  
  &emsp; `virtualenv --python=python3.8 .venv_3_8`
  
`.venv\Scripts\activate` or `source venv\bin\activate`  

Deactivate

Duplicate
  &emsp; `pip freeze > requirements.txt`  
  &emsp; `pip install -r requirements.txt`  

    
#### 3. Installation
Right click on the file and then Elevate!

    
### 3. Windows    
(Time for Boeing? Oh, there is PowerShell like Linux.)   

|	              | Linux	                                  | Windows                       |           
|---------------------|-------------------------------------------|-------------------------------|
|File system	      | EXT2, EXT3, EXT4, Reisers FS, XFS and JFS |	FAT, FAT32, NTFS and ReFS |
|Type of kernel used  | Monolithic kernel                         |	Microkernel               |

Hardware specification `cmd` and then `systeminfo`  
Copy file  
`> xcopy *.txt my_folder`  
Move file or directory   
`> move stats.doc, morestats.doc c:\statistics`	
The move command is moving the directory "example" in the current directory to another directory called "new" that is also in the current directory.
> move example new

Remove file
> del *.txt
Remove directory
> rd -r "C:/code_server"
Find 
File
> dir python.exe /s /p
Text string in multiple document
> find /i "glob" "C:\Users\ccho\Documents\code\*.py"
Current path: > echo %cd% or > cd
Hidden file > dir /ah
Listing
Only file name > dir /b
Run two application at once: 
    Win + R (to open dialog) and 
          type like "C:\Program Files\GIMP 2\bin\gimp-2.10.exe" -n

Log information (like software run and power up): 
    Win + R (to open dialog) and type eventvwr
          Event Viewer (Local) -> Windows Logs -> Application



#### 3-1. PowerShell

help command is `Get-Help Get-ChildItem`   
    
Only show file name: `> Get-ChildItem 'yourPath' | select BaseName`  
  &emsp; `> Get-ChildItem 'yourPath' | select Name`  

  &emsp; Count number of file `> Get-ChildItem | Measure-Object | %{$_.Count}`  

  &emsp; There is command line history.    
  &emsp; Folder size `> Get-ChildItem -Recurse | Measure-Object -Sum Length`
  &emsp; Copy file or folder  
  &emsp;&emsp; File `> copy-item .\2021-01-09-03-02 C:\project\RADEC\finger\` 
  &emsp;&emsp; Folder `> copy-item .\2021-01-09-03-02 C:\project\RADEC\finger\ -recurse`

  &emsp; Multiple files: 
  &emsp;&emsp; `PS> Copy-Item -Path C:\PointB\*,C:\PointC\*,C:\PointD\* -Destination C:\PointE`

Sorted by 
> get-childitem | sort-object -property name, creationtime, lastwritetime

This will sort by name and created time and then last saved.

See inside of subfolder: `Get-ChildItem -recurse`  

See all files in sub directories: `> get-childitem -recurse -file` from  Get-ChildItem (Microsoft.PowerShell.Management) - PowerShell | Microsoft Docs


Open File Explorer `> start .`  
Open program for example Notepad `> Notepad test.txt`  

Find file

    Get-Childitem –Path C:\ -Include *HSG* -Recurse -ErrorAction SilentlyContinue
    C:\code\diplomat\mapping\index> get-childitem -path 
    C:\code\diplomat\mapping\index\* -include *.js
  
  &emsp; (path parameter should be there with asterisk) 

See hidden file: `dir -force or get-childitem . -force`    
See only directory: `Get-ChildItem C:\Foo -recurse -directory`  

To see PATH, > PATH or > echo %PATH%  
Update PATH   
Permanently > setx /M path "%path%;C:\your\path\here\"  
Refresh PATH: Environment Vars (like PATH) have changed. Close/reopen your shell to see the changes (or in powershell/cmd.exe just type `refreshenv`).  

Remove multiple `> Remove-item file-path, file-path1, file-path2`

Screen size
> Get-WmiObject -Class Win32_DesktopMonitor | Select-Object ScreenWidth,ScreenHeight

In a multi monitor environment you can get the info for all monitors with:

    > Add-Type -AssemblyName System.Windows.Forms
    > [System.Windows.Forms.Screen]::AllScreens

Hardware    
CPU usage by `> piwmic cpu get loadpercentage`  
Network  
127.0.0.1 is the loopback Internet protocol (IP) address also referred to as the “localhost.”

Screen cast:   
Game bar by Windows button with G key
Works at Windows 10  
`> ffmpeg -f gdigrab -framerate 30 -offset_x 10 -offset_y 20 -video_size 1920x1080 -show_region 1 -i desktop output.mkv`  
`> ffmpeg -f gdigrab -framerate 30 -offset_x 0 -offset_y 0 -video_size 1920x1080 -show_region 1 -i desktop output.mp4` – looks like not working
 
Display directory
Subdirectory and its files > dir /s 
Only subdirectory > dir /ad 


#### 3-2. Command Prompt

FINDSTR - Searches for patterns of text in files  
  &emsp; To find relevant files, you can run the FINDSTR command from an elevated (admin) command prompt:    
  &emsp; example `FINDSTR /i /s "NetFx40_LegacySecurityPolicy" c:\*.exe.config`    
  &emsp;&emsp; This command will search all ."exe.config" files on the c: drive partition for the "LegacySecurityPolicy" setting. Repeat the command for each drive partition on the system. 
  
  
### 4. Linux 

List installed software package: `$ dpkg-query -l | grep uhd`   
  &emsp;          Version? `$ dpkg -s <software> like $ dpkg -s libboost-dev`  

Search the Internet to find tool `$ aptitude search <package name>`   
  &emsp;    `$ aptitude search boost`  
  &emsp;&emsp;  If default version of tool is behind latest – consider add their repository and run installation 

Run a bash file `$ ./<file name>`   
See only folder: `$ ls –g –d -- */` or `$ ls -d */`  

Only directory display `$ ls –g –d */`  
  &emsp; `$ ls –g –d <sub directory>/*/`  
  &emsp; `$ ls -IR <sub directory>/*`     
  &emsp; all sub directories `ls -R | grep /`
  
See hidden file `$ ls –g –a` or `$ ls –g -al`  
Display all files, directories and sub directories of the current directory `$ ls -lR`  
    
show all the files in a flow `$ ls -lR | more`   
See hidden folder and file size `$ du -hs .[^.]*`  
List by file size `$ ls –l –S` (largest first) `$ ls –l –S –r` (smallest first)

Display all files in the subfolder by modified date  
  &emsp;  `$ find /var -maxdepth 2 -type d -printf "%p %TY-%Tm-%Td %TH:%TM:%TS %Tz\n"`

Open a File Browser From Your Current Command Prompt/Terminal Directory $ nautilus .

Move
Move file only if destination does not exist $ mv -n

Coloring Terminal: "export LS_COLORS='rs=0:di=01;34:ln=01;36:mh=00:pi=40;33'" in ".bashrc" [ref](https://unix.stackexchange.com/a/150/275019)   
    
Multi job running in one Terminal  
To pause job: control + z  
To see running programs: `$ jobs`  
This will start last paused command in background by appending & in command: `$ bg`  
Move Background Commands to Foreground: `$ fg 1`  
Ended job:  
    
```
    $ ps
    $ kill <ID>
``` 
    
Or `$ kill %<job no.>`    
run a command which will survive terminal close    
`$ nohup <task> &` like `$ nohup python test.py &`   
To check status, "nohup.out" or `$ ps r`  

The cleanest way of killing a user terminal login session is sending a SIGHUP to all processes – the "hangup" signal, which would also be sent upon closing a terminal window or a SSH connection. `pkill -HUP -t pts/1` This one also work for NoMachine
    
    
Terminal not opening (in NoMachine or direct display)     
  &emsp; If you couldn’t use Python version change, there is alternative software called Terminator (through PuTTy):    
  &emsp; `$ sudo apt --fix-broken install`  
  &emsp; `$ sudo apt-get install terminator`  
  &emsp; also you could install DEB file using "apt-get" like `sudo apt-get install ./<DEB file>`    

  &emsp; If NoMachine error   
  &emsp;&emsp;  Display not Available  
  &emsp;&emsp;  `sudo usr/NX/bin/nxserver –-status if disabled`  
  &emsp;&emsp;  `sudo usr/NX/bin/nxserver –-restart`  
  &emsp;&emsp;  &emsp;    If still show the error  
  &emsp;&emsp;  &emsp;    `sudo /usr/NX/bin/nxserver –-update`
    
  &emsp; Exit correctly NoMachine    
  &emsp;&emsp; Please, use “Quit NoMachine service” select on NoMachine icon on right top menu bar   
  &emsp;&emsp; When you use again, please connect with ssh and run  
  &emsp;&emsp; `sudo /usr/NX/bin/nxserver --status`  
  &emsp;&emsp; `sudo /usr/NX/bin/nxserver –startup`  

  &emsp; NoMachine in Nvidia product   
  &emsp;&emsp;           From [this weblink](https://downloads.nomachine.com/linux/?id=30&distro=Arm) NoMachine for ARM  
  &emsp;&emsp;  `sudo tar zxvf nomachine_8.4.2_1_aarch64.tar.gz`    
  &emsp;&emsp;  then please follow ReadMe

Symbolic link
If different name
$ ln –s temp temporary will be temporary -> temp
Make same file or folder name (full path required)
$ sudo ln -s -t /Results /media/nvidia/Storage/Results/BIN_Files
will make /Results/BIN_Files -> /media/nvidia/Stoarge/Results/BIN_Files and t means target
Count line in the file $ wc -l doc.txt
File search by date $ find /etc/ -type f -ls | grep 'Jan 22'
File search by data and type $ find . -type f -iname "*.json" -ls | grep 'Jan 22' | wc -l

Find text in the file 
  &emsp;   ` $ ack ‘to\(device\)’` for special character ‘\(‘ or \\\(  
  &emsp;    Ignore some directory `$ ack --ignore-dir=.venv_3_8 --ignore-dir=experiments --ignore-dir=option num_workers`

PATH could be modified at ~/.profile (not at /etc/environment, because it is for system-wide environment variables.)

To check physical volume of local volume $ df –h /work

GPU card hardware specification $ lshw –C display

Super User
What is my SU password by default? 
The procedure to change the root user password on Ubuntu Linux:
-	Type the following command to become root user and issue passwd:
sudo -i
passwd
-	set a password for root user in a single go:
sudo passwd root

Test it your root password by typing the following command:
su -
See here for full instructions.


Linux Server
Network configuration $ ip route show $ ip addr show
List of user $ cut –d: -f1 /etc/passwd or 
$ less /etc/passwd, which will display
User name
Encrypted password (x means that the password is stored in the /etc/shadow file)
User ID number (UID)
User’s group ID number (GID)
Full name of the user (GECOS)
User home directory
Login shell (defaults to /bin/bash)

History of what was going on  
         &emsp; `$ vi /var/log/Xorg.0.log`  
         &emsp; On Unix-like operating systems, Xorg is the executable of the X Window System server 
Edit file in server using IDE
Atom Remote-Sync https://atom.io/packages/remote-sync 
File → Add Project
"hostname": "10.100.10.151",
"port": "22",
"transport": "scp"
       All command line of other user
           cat /var/log/auth.log | grep <user name> only with sudo
           cat /home/<user name>/.bash_history  all last 2,000          

Change file permissions
To change the permissions of all of the files within that directory, type "chmod -R 755 directoryname" . (Replace "directoryname" with the actual name of the directory.)
If you wish to only change permissions for one file, type "chmod 755 filename".
If not work, sudo chmod -R 777 file/folder
Hardware spec $ lshw –short, for CPU $ lscpu
    
    
#### Copy file to local machine    
Linux to Linux      
  &emsp; `$ scp <source file> <destination file>`   
  &emsp; `$ scp username@example.com:/remote/path/to/file /local/path`  
  &emsp; White space

```    
scp user@example.com:"'web/tmp/Master File 18 10 13.xls'" .
scp user@example.com:"web/tmp/Master\ File\ 18\ 10\ 13.xls" .
scp user@example.com:web/tmp/Master\\\ File\\\ 18\\\ 10\\\ 13.xls .
```
 

Many file together (copy list of files) 
  &emsp; `xargs --arg-file=list.txt cp --target-directory=new_folder`

Linux to or from Windows (pscp is from PuTTY webpage and CMD in Windows)   
  &emsp; `> pscp wwang@10.100.10.151:/home/ccho/test.txt C:\pre_trained_model`  
  &emsp; `> pscp -P <port number>  c:\documents\foo.txt user@example.com:/tmp/foo`  
  &emsp; `> pscp -P 22 c:\documents\foo.txt user@example.com:/tmp/foo`  

Folder should be existed.   
`> pscp –r wwang@10.100.10.151:/home/ccho C:\pre_trained_model`  
Folder ccho will be copied under pre_trained_model (pre_trained_model/ccho)  

Avoid overwriting existing file  
This may work `rsync -a -v --ignore-existing src dst` ([ref](https://stackoverflow.com/a/25342295/5595995)) 


Different user could use different Tensorflow with CUDA by put these on the "~/.bashrc"  
```    
export CUDA_HOME=/usr/local/cuda-old/cuda-9.0  
export C_INCLUDE_PATH=${CUDA_HOME}/include:${C_INCLUDE_PATH}  
export PATH=/usr/local/bin:${CUDA_HOME}/bin:${PATH}   
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:${CUDA_HOME}/lib64:${CUDA_HOME}/extras/CUPTI/lib64:${LD_LIBRARY_PATH}  
export LIBRARY_PATH=${CUDA_HOME}/lib64:${LIBRARY_PATH}  
```    
  &emsp; And then check PATH, to put "/usr/local/bin" before "/usr/bin"  
  &emsp; When install program, use `$ pip install –user <program name>` 

Running a simple local HTTP server
$ python –m http.server
$ python –m http.server 7000

How to Start a Linux Process or Command in Background
If a process is already in execution, such as the tar command example below, simply press Ctrl+Z to stop it then enter the command bg to continue with its execution in the background as a job.
You can view all your background jobs by typing jobs. However, its stdin, stdout, stderr are still joined to the terminal.
You can as well run a process directly from the background using the ampersand, & sign.

Detach from Terminal  
From a terminal window, type in  
    ```
nohup geany > /dev/null
disown
    ```
or  
    ```
nohup geany >/dev/null &
disown
    ```

One of the following 2 should work:  
    ```
$ nohup redshift &
    ```
or  
    ```
$ redshift &
$ disown
    ```

View detached process
With & and disown you do not change the PID [1] of the process.
If you do not see it in the ps -p <YOURPID> output, it is not any more running.
$ ps -l -p 10795
Check ongoing process 
ps -u vivek User “vivek”
ps -U root -u root -N Exclude “root” user
ps -aux | less All processes

    
#### 4-1. Red Hat Enterprise Linux (RHEL)      
  &emsp; To update package `sudo yum update` or `sudo yum check-update`    
  &emsp; To update individual packege, please follow [Software Collection](https://www.softwarecollections.org/en/scls/user/rhscl/)  
  &emsp; Operating System information `rpm --query centos-release`
    

### 5. Git  
    
Global Information Tracker invented by Linux Torvalds (he again?)

    
#### 5-1. Gitea

Installation method 1
(1)	Install Chocolatey (from https://github.com/chocolatey/choco/wiki/Installation#install-with-cmdexe)
Open CMD with Elevate!
> @"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
(2)	Install Git (from https://chocolatey.org/packages/git) 
> choco install git
(3)	Install Gitea (from https://discourse.gitea.io/t/installation-on-windows-server-2012-r2-not-working/105) 
Download Windows binary
Move to C:\gitea and change to gitea.exe
Test is by > gitea.exe web

Installation method 2
From Gitea webpage

Error
Found option without preceding group  
Just add after header in my.cnf file
[mysqld]
default-time-zone = "+08:00"


Backup
su git. Run ./gitea dump -c /path/to/app.ini
for example, in Dell server, 
    su git
    cd ~ no sudo privilege so need to run at own “home” folder
    gitea dump -c /etc/gitea/app.ini

Z:\gitea>gitea dump -c custom/conf/app.ini – this will make a ZIP file
Or
Z:\gitea>gitea dump

If not work, there is manual way
1.	dump db (I use postgresql, so pg_dump) by > gitea dump db /custom/conf/app.ini
2.	copy git repos
3.	copy /var/lib/gitea
File saved in Dell-Precision:/media/storage/gitea_backup and FENNTI:/media/HDDD/gitea_backup

If you couldn’t find “git” account password (change the account password) 
sudo -i
passwd git
Push
Files: git add ., git commit –m “First commit”, git push origin master
Directory: git add <directory> 

Clone
wwang@10.100.10.151:/home/ccho/test.txt C:\pre_trained_model
> git clone ccho@localhost:ccho/RAOS.git 
This isn’t working in server, so
ccho@10.100.10.151:/ccho/RAOS.git? 
http://localhost:3000/ccho/RAOS.git
single branch like release version $ git clone --single-branch --branch <branch-name> <remote-repo-url>
like $ git clone -b v1.3 --single-branch http://192.168.3.21:3000/ywu/diplomat.git

[Visual explanation](http://marklodato.github.io/visual-git-guide/index-en.html#merge)  
    
My user name and other information     
  &emsp; To see `> git config --global user.name` and `> git config --global user.email`    
  &emsp; Saved in ".git/config so" `> vi .git/config`    
  &emsp; To set     
  &emsp;  &emsp;Setting your Git username for every repository on your computer    
  &emsp;  &emsp; `> git config --global user.name "Bob"` and `> git config --global user.email bob@example.com`    

  &emsp; Setting your Git username for a single repository  
  &emsp;  &emsp; Open Git Bash.  
  &emsp;  &emsp; Change the current working directory to the local repository where you want to configure the name that is associated with your Git commits.  
  &emsp;  &emsp; Set a Git username:  
  &emsp;  &emsp; `$ git config user.name "Mona Lisa"`  
  &emsp;  &emsp; Confirm that you have set the Git username correctly:  
  &emsp;  &emsp; `$ git config user.name`  
  &emsp;  &emsp; > Mona Lisa  
  &emsp; [To see saved password](https://stackoverflow.com/a/39608906/5595995) using Credential Manager in Windows

Select non tracking files
Add the following line to .gitignore:
/Hello.class
This will exclude Hello.class from git. If you have already committed it, run the following command:
git rm Hello.class
If you want to exclude all class files from git, add the following line to .gitignore:
*.class
Directory dir_to_ignore/ - Windows
                  **/dir_to_ignore – Linux
                  
List all of the already committed files being tracked by your git repo.
> git ls-tree --full-tree -r --name-only HEAD

Experimental code: new branch suggested https://stackoverflow.com/a/15633480/5595995 
Branching: https://thenewstack.io/dont-mess-with-the-master-working-with-branches-in-git-and-github/
Check where you are by (Firstly run > git fetch command to update your remote-tracking branches) > git branch –all, if you are in the different branch, please move to by > git checkout <branch name>
1.	Create a new branch:
> git checkout -b <branch name >
2.	Edit, add and commit your files.
3.	Push your branch to the remote repository:
> git push -u origin <branch_name> 
Reference: 
https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging 
https://stackoverflow.com/a/1710474/5595995

Check if your local branch is up-to-date with the origin one
Firstly do > git fetch this will receive current state in remote branch 
> git status -uno or > git fetch --dry-run The second command should have the Internet connection.
> git diff master origin/master or for summary  > git diff --stat --color master..origin/master

To see all remote branches: > git fetch origin

Too many object during push
Probably database or virtual environment uploaded
You will see large file in .git/objects/pack
The solution could be rewrite history

See change history  
  &emsp; `$ git log -p <file name>`
  &emsp; or for GUI    
  &emsp; `$ gitk <file name>`  
Version conflict  
  &emsp; Git refusing to merge unrelated histories on rebase `> git pull origin HEAD –allow-unrelated-histories`  
  &emsp; or  
  &emsp; `> git merge origin/master -–allow-unrelated-histories`
  &emsp; [Pulling](https://www.atlassian.com/git/tutorials/syncing/git-pull)
    
Recover deleted file that removed during merge:  
  &emsp; You can checkout files from any commit into your current branch. `git checkout <commit hash or branch name> -- path/to/file.`  
Add file or folder to existing git repository
> git init, git add <file name>, git commit –m “Added”, git remote add origin <remoter repository URL> # Sets the new remote, git remote –v # Verifies the new remote URL, git push origin master
https://help.github.com/en/articles/adding-an-existing-project-to-github-using-the-command-line
git add README, git add <folder>/*, or even git add *  
`git remote –v` # Verifies the new remote URL  
    
Remove file  
  &emsp; `git rm <file>` both local and remote  
  &emsp; Or     
  &emsp; `git rm -–cached <file>` only remote  
  &emsp; `git commit -m <message>` and then `git push origin <branch name>`  
  &emsp; `git push origin <branch>`   
Removing a remote  
  &emsp; Use the `> git remote` rm command to remove a remote URL from your repository.  
  &emsp; `> git remote rm destination` for example, `> git remote rm origin`  
Removing repository  
  &emsp; [Under the Setting](https://docs.github.com/en/repositories/creating-and-managing-repositories/deleting-a-repository)    
Deleting account  
  &emsp; [Under the Setting](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-your-personal-account/deleting-your-personal-account)     


Git pull - Please move or remove them before you can merge  
  &emsp; `> git clean –d –f`   
  &emsp; Warning this will remove file in local host

  &emsp; To make update local master to remote origin/master  
```    
> git branch master --set-upstream-to=origin/master
> git fetch
> git merge
```
    
  &emsp; For example
```
> git branch sigma_server --set-upstream-to=origin/sigma_server
> git fetch
> git merge
```
  &emsp;   &emsp; If there is error like
```
    ccho@SIGMA-ARS:/media/wwang/WorkDir/projects/Emulsefai$ git merge
error: merge is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit -m 'To merge'
```
  &emsp;   &emsp; Then, try these steps
```    
> git add .
> git commit -m 'To merge'
> git push -u origin sigma_server
```
    
Undo a git add - remove files staged for a git commit
> git reset filename.txt it will remove a file named filename.txt from the current index, the "about to be committed" area, without changing anything else.

To undo `> git add .`   
&emsp; Please use `> git reset (no dot)`
    
Release

    > git checkout master (optional)
    > git tag -a version_1 -m “The first version”
    > git push origin –-tags version_1 or git push origin version_1
	
List of tags: `> git tag –l`  
Change to tag: `> git checkout tags/<tag name>`   
To see message in each tag `> git tag -l -n<line>`   
  &emsp; ex) `> git tag -l -n9`  

Branch with specific commit   
`> git checkout <branch>`  
`> git log` – to see commit number  
`> git checkout -b <new branch> <commit number>` 
No white space at the end of the command   
    
Is it possible to add .git directory in sub directory to git?      
  &emsp; Two solutions  :
  &emsp; `> mv .git git` and then archive the folder.

  &emsp; Compress the dependency “.git” folder, and archive that. 

  &emsp; If you see error like fatal: in unpopulated submodule 'common'  
  &emsp;   &emsp; Removing the directory from git and adding it again worked for me:  
  &emsp;   &emsp;  `> git rm --cached <directory>`  
  &emsp;   &emsp;  `> git add <directory>`

  •	Is the external repository something you own yourself and are likely to <ins>push</ins> code back to? Then use a submodule. This gives you the quickest and easiest way for you to push your changes back.
    
  •	Is the external repository third party code that you are unlikely to push anything back to? Then use a subtree. This gives the advantage of not having to give people permissions to an extra repo when you are giving them access to the code base, and also reduces the chance that someone will forget to run a git submodule update. ([Martin Owen](https://martowen.com/2016/05/01/git-submodules-vs-git-subtrees/) and  [Adding a New Subproject](https://training.github.com/downloads/submodule-vs-subtree-cheat-sheet/))
 

##### Sub
    
[Subtree and submodule](https://martowen.com/2016/05/01/git-submodules-vs-git-subtrees/)  
    •	Submodules are easier to <ins>push</ins> but harder to pull – This is because they are pointers to the original repository  
    •	Subtrees are easier to <ins>pull</ins> but harder to push – This is because they are copies of the original repository  

Subtree   
  &emsp; `$ git subtree add --prefix <folder name> <repository address> <branch> --<option>`  
  &emsp; This command will put the branch of the repository at the folder. The repository name will be changed to the folder name. Regarding the option, if you want to not carry the history, please use squash.   
  &emsp; `$ git subtree add --prefix nn/NN_tools http://192.168.3.21:3000/rsandler/NN_tools.git master --squash` this will bring all files in "NN_tools" to "nn/NN_tools" (it won’t be "nn/NN_tools/NN_tools")


  &emsp; Pulling from a subtree  
  &emsp; `$ git subtree pull --prefix <sub directory> <web address of the repository> <branch> --squash`  
  &emsp; `$ git subtree pull --prefix neural_network/nuscan http://10.1.11.79:3000/prelich/NUSCAN.git inter_ii --squash`  

Submodule  
  &emsp; If you already have cloned a repository and now want to load it’s submodules you have to use submodule update.  
  &emsp; `git submodule update --init`  
  &emsp; If there are nested submodules:  
  &emsp; `git submodule update --init –recursive`   

  &emsp; `git submodule update –remote`  

  &emsp; remove submodule, `$ git rm <path-to-submodule>`  
  &emsp; This removes the filetree at <path-to-submodule>, and the submodule's entry in the .gitmodules file. I.e. all traces of the submodule in your repository proper are removed  
 
Virtual environment
> pip freeze requriements.txt and put the requirements.txt on the repository http://libzx.so/main/learning/2016/03/13/best-practice-for-virtualenv-and-git-repos.html 
https://stackoverflow.com/questions/6590688/is-it-bad-to-have-my-virtualenv-directory-inside-my-git-repository 

in Windows OS: > python -m virtualenv .venv_py_3_30
   and then > .venv_py_3_30\Scripts\activate

Markdown (read me MD file)
Github's Atom text editor has a live-preview mode for markdown files. 
The keyboard shortcut is CTRL+SHIFT+M.


### 6. Tensorflow

Load pre trained weight
Actual reading of pre trained weight is http://192.168.3.24:3000/ccho/ENNTRI_temp/src/branch/master/VideoSuperResolution/VSR/Backend/TF/Framework/Trainer.py#L155-L164    (Guide from Tensorflow: https://www.tensorflow.org/api_docs/python/tf/compat/v1/train/Saver)

Install Keras in Anaconda: `conda install -c anaconda keras-gpu`     
Install using pip `pip install tensorflow-gpu==1.15`    
> tensorboard --logdir=C:\pre_trained_model\VORGNet\DO-ckpt_2019_01_17 --host localhost --port 6006   
This will show at http://localhost:6006/   
For multiple training records   
> tensorboard --logdir=Full_Random:R20_05-06_09-07,Partial_Random:R24_05-07_14-42    

To see input and output tensors in PB file, Amazon SageMaker will recognize this as a loadable TensorFlow model. Your directory and file structure should look like this [1]:
$ saved_model_cli show --all --dir <directory> 
PB file should be in the directory. 


### 7. Keras
    
Build neural network model  
Using two tensor data structure  
    
    from keras.models import Model
    # define model input
    visible = Input(shape=dim)
    den1 = Dense(y.shape[1], activation='softmax')(fl1)
    model = Model(visible, den1)  # Input and output tensor

Custom layer class should have __init__, build and call functions.    
If not, you may see an error:  
'This model has not yet been built. '  
ValueError: This model has not yet been built. Build the model first by calling build() or calling fit() with some data. Or specify input_shape or batch_input_shape in the first layer for automatic build.       
Example 
    
    from keras.models import Sequential
    # input image width, height and color channel
    dim = (128, 128, 3)  
    model = Sequential()
    model.add(usresnet(n_fil=48, n_cnn=3, input_shape=dim))                          

 Inference
    
    loaded_model = tf.keras.models.load_model('/tmp/model')
    x = tf.random.uniform((10, 8))
    assert np.allclose(model.predict(x), loaded_model.predict(x))
        
  &emsp; To see model structure
  &emsp; `self.net.summary()`
         
  &emsp; To see kernel weight
    
    self.net = tf.keras.models.load_model(path)	
    self.net.get_layer("dense_1").kernel
    self.net.n_cats = self.net.get_layer("dense_3").kernel.shape[1]

Architecture   
  &emsp; [Premade with pre-trained weights](https://www.tensorflow.org/api_docs/python/tf/keras/applications) 

Keras model used in Jetson Nano (TF-TRT)  
  &emsp; [example](https://www.dlology.com/blog/how-to-run-keras-model-on-jetson-nano/)
    
    
### 8. Pytorch
    
Tensor  
`torch.tensor([0, 1, 2], type=torch.int8, device=device)` [ref](https://pytorch.org/docs/stable/tensors.html)  
    
In Anaconda  
    `> conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch` [ref](https://pytorch.org/)

Tensor -> Numpy array  
  &emsp; `b = a.numpy()`  
  &emsp; In case the tensor is (or can be) on GPU, or in case it (or it can) require grad, one can use `b = a.detach().cpu().numpy()`  

I recommend to uglify your code only as much as required.    
Increase GPU usage [ref](https://towardsdatascience.com/7-tips-for-squeezing-maximum-performance-from-pytorch-ca4a40951259)    
&emsp; Processing speed up including GPU usage: [Squeeze](https://towardsdatascience.com/7-tips-for-squeezing-maximum-performance-from-pytorch-ca4a40951259)    
PTH is saved neural network model and [how to open](https://pytorch.org/tutorials/beginner/saving_loading_models.html#export-load-model-in-torchscript-format)  
[Hello world!](https://nestedsoftware.com/2019/08/15/pytorch-hello-world-37mo.156165.html)  
[Using built in neural network model](https://pytorch.org/torchx/latest/examples_apps/lightning_classy_vision/train.html)   
[Using built in neural network model with own dataset](https://pytorch.org/torchx/latest/examples_apps/lightning_classy_vision/train.html)  
[Make dataset using built-in function](https://stanford.edu/~shervine/blog/pytorch-how-to-generate-data-parallel) 
    
Force to use GPU [ref](https://wandb.ai/wandb/common-ml-errors/reports/How-To-Use-GPU-with-PyTorch---VmlldzozMzAxMDk)  
&emsp; To check if GPU seen: `a = torch.cuda.FloatTensor()`  
&emsp; `device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")`  
&emsp; PyTorch provides a simple to use API to transfer the tensor generated on CPU to GPU. Luckily the new tensors are generated on the same device as the parent tensor.
    
```    
X_train = X_train.to(device)
X_train.is_cuda
True
```    

&emsp; The same logic applies to the model. 

```
model = MyModel(args)
model.to(device)
```
Deployment  
&emsp; [Weight to TensorRT format](https://forums.developer.nvidia.com/t/how-to-directly-convert-a-trained-pytorch-model-into-tensorrt-model-there-are-already-pth-files-ready-after-training/240929/2)  
  
    
### 8. Boost
Time
```
#include <boost/date_time/gregorian/gregorian.hpp>
#include <iostream>
using namespace boost::gregorian;

date d = day_clock::universal_day();
std::cout << d.day() << " " << d.month() << " " << d.year();
```

    
### 9. Unity3D

  <ul> 

View change   
Work with computer code      
&emsp;    (1) Import New Asset in Unity3D  
&emsp;    (2) Attach to Unity in Visual Studio - this is basically compiling C# files in the Asset Folder   

Depth map  
Example  
Step   
(1) add plane and object  
(2) selection “Main Camera”  
(3) add C# code and Shader using add Asset by right click button   
(3) connect C# code by using Add Component under Inspector  
     Like "ImageSynthesis.cs"  
(4) Add Two Shaders code in Shader Setup  
(5) Adjust Camera Clipping Planes  
(6) add C# code for Save Captures button like "ImageSaver.cs"  
(5) Play button and Save Captures  
 
  </ul>

ImageMagick

  <ul>

C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_Magick++_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_jpeg-xl_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_webp_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_MagickCore_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_lcms_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_zlib_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_MagickWand_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_libheif_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\mfc140u.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_bzlib_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_liblzma_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\msvcp140.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_cairo_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_libraw_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\msvcp140_1.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_exr_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_librsvg_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\msvcp140_2.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_flif_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_libxml_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\msvcp140_atomic_wait.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_freetype_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_libzip_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\msvcp140_codecvt_ids.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_fribidi_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_lqr_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\vcomp140.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_glib_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_openjpeg_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\vcruntime140.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_harfbuzz_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_pango_.dll   
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\vcruntime140_1.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_jp2_.dll  
C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\CORE_RL_png_.dll  

  </ul>

C++ API  
    
### 10. OpenCV  
    
Installation of C++   
For Pypi `pip install opencv-python`  

`> conda install opencv` from https://stackoverflow.com/a/27052223/5595995 

    import cv2
    cv2.__version__

3.4.4 for Python 3.6 

### 11. ROS  
    
Sensor   
Convert sensor message to ROS topic    

How to read the BAG file

    (Pdb) import rosbag
    (Pdb) bag = rosbag.Bag(bagfile)
    (Pdb) print(bag)
    path:        /mnt/kalibr/imu_april/imu_april.bag
    version:     2.0
    duration:    1:11s (71s)
    start:       Jul 07 2014 11:43:25.79 (1404733405.79)
    end:         Jul 07 2014 11:44:37.69 (1404733477.69)
    size:        996.5 MB
    messages:    17259
    compression: none [960/960 chunks]
    types:       sensor_msgs/Image [060021388200f6f0f447d0fcd9c64743]
                 sensor_msgs/Imu   [6a62c6daae103f4ff57a132d6f95cec2]
    topics:      /cam0/image_raw    1439 msgs @  20.0 Hz : sensor_msgs/Image
                 /cam1/image_raw    1439 msgs @  20.0 Hz : sensor_msgs/Image
                 /imu0             14381 msgs @ 10.0 kHz : sensor_msgs/Imu

Read information by bag.

```
For some in 
    bag.read_messages(topics=”/imu0”):
        Print (some)
```

### 12. Database

A system catalog is a group of tables and views that incorporate vital details regarding a database.
  <ul>

  fact tables hold the measurements, and dimension tables provide the descriptive attributes to understand those measurements.   
  Star schema: This schema contains various dimension tables connected to a central fact table. It is simple and easy to understand, making it suitable for straightforward queries.  
  Snowflake schema: An extension of the star schema, the snowflake schema consists of a fact table and multiple dimension tables with additional layers of normalization, forming a snowflake-like structure. It reduces redundancy and improves data integrity.   
  Galaxy schema: Also known as a fact constellation schema, it contains two or more fact tables that share dimension tables. This schema is suitable for complex database systems that require multiple fact tables. [diagram](https://www.datacamp.com/blog/top-21-data-engineering-interview-questions-and-answers)  

  </ul> 

Data Lake
Search
Elasticsearch  
Run Elasticsearch locally To try out Elasticsearch on your own machine, we recommend using Docker and running both Elasticsearch and Kibana. Docker images are available from the Elastic Docker registry.

### 13. Pandas
Get row of certain value df.loc[df['lbls'] == 1]
Get only index of certain value df.index[df['lbls']==1].tolist()[0]


### 14. MongoDB
Hello world using Java language   
You may need MongoDB and MongoDB Driver (driver will be called during compile by 
<dependencies>
    <dependency>
        <groupId>org.mongodb</groupId>
        <artifactId>mongodb-driver-sync</artifactId>
        <version>3.7.1</version>
    </dependency>
</dependencies>
    In the pom.xml file in Marven


### 15. Cloud Computing

 
Pros of Microservices
Implementing the microservice architecture simplifies the software development procedure. It also makes it easier to maintain the software in the long run. Here are some of the pros of using microservice architecture:

Scaling up becomes easier
In the microservices architecture each service is designed, developed, and deployed independently. So, if one part of the software needs to be updated, we can update and use the microservice that handles that functionality.
Here in the entire system need not be taken down and deployed again. This enables a seamless update process and functioning of the software system.
Leads to Improved Fault Tolerance
Large applications that have multiple services installed within have better fault tolerance towards the failure of any one module.
Applications within microservices could continue working even if one service fails. This is because of the loose coupling between the services. Failure of one microservice does not affect the working of others.
Ease of understanding of the codebase of the software system
As one module has one responsibility encapsulated within, it becomes easier to understand the code base for that module.
It is easier to design a module keeping in mind the functionality of only that module. Understanding the specific functionality of each module is relatively more straightforward.
Gives you scope for experimenting with different technologies
Developers have the flexibility to experiment with different technologies while creating various services.
There are lesser technology dependencies between the modules. Rolling back to the previous iterations is less complicated.
Independent Deployment of each module
Since microservices are separate modules, they can be deployed independently in any application. If any module is modified, then the entire application need not be rebuilt and deployed.
Smaller codebases mean easier and quicker deployment. This is because there are lesser dependencies to take care of within the services.
Independent deployment of individual services also makes continuous deployment possible. Thus ensuring that the software stays updated for users at all times.

Cons of Microservices
As with any system, microservices have certain drawbacks as well. The cons are similar to the ones that are faced with distributed systems. The following are a few of the issues faced while adopting this architecture:

Increased Complexity of Communication Between the Services
Splitting an application into multiple smaller modules increases the communication overhead. Developers have to be extra cautious while handling requests between the different modules.
The way different systems communicate could vary, and there might be a need for an interpreter. This can increase the complexity of deploying the entire system at once.
Requires More Resources
With an increasing number of microservices, the resources needed to implement them increases as well.
Multiple databases and logs would need to be maintained. Transaction management between the services would increase the overhead of maintaining the records.
Global Testing and Debugging is Difficult
Testing a monolithic application is considerably simpler as compared to a microservice-based software. We just need to launch our app and ensure and test its connectivity with the underlying database.
With microservices-based applications, each service needs to be launched and tested individually first. Then the application as a whole needs to be tested again, once all the services are launched.
Not Practical for Small Applications
Microservices architecture is a good option for bigger applications. But, for smaller apps, it will probably be more time consuming and challenging to implement.
Relatively Complex Deployment
The deployment could be a complicated and challenging procedure. It would need coordination between multiple services during deployment. It would not be as simple as deploying a WAR file in a container.

All in all, we have a clear picture of microservices. Microservices have clear advantages over monolithic systems.
However, they do have some cons as well. The disadvantages are mainly based on how you are using it.
Microservices are apt for large applications that have heavy dependencies. Monolithic systems are still a better option for smaller, less complex, and easy to debug applications.
The bottom-line, microservices is the new development methodology. And it is something every developer must consider when designing the application architecture.


### 16. AWS  
    
    
Deployment   
  &emsp; 1) Update code in local machine  
  &emsp; 2) Make a stack using Pynt  
  &emsp; 3) Upload to AWS  

CLI: Command Line Interface   
[Basic command](https://towardsdatascience.com/15-docker-commands-you-should-know-970ea5203421) 
 

EC3 for neural network  
SageMaker for Neural network with S3 Bucket  
  &emsp; Pipeline    
  &emsp;&emsp; https://docs.aws.amazon.com/sagemaker/latest/dg/ei.html  
  &emsp;&emsp; https://aws.amazon.com/blogs/machine-learning/using-amazon-sagemaker-inference-pipelines-with-multi-model-endpoints/
  
  &emsp;Pre trained model in SageMaker:  
  &emsp;&emsp; https://stackoverflow.com/a/62980512/5595995   
  &emsp;&emsp; Tensorflow and MXNet: [Bring your own pre-trained MXNet or TensorFlow models into Amazon SageMaker | AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/bring-your-own-pre-trained-mxnet-or-tensorflow-models-into-amazon-sagemaker/)         
  &emsp;&emsp; With Docker Container: https://stackoverflow.com/a/58346333/5595995     

  &emsp; Docker Container to SageMaker deployable: [aws/sagemaker-inference-toolkit: Serve machine learning models within a 🐳 Docker container using 🧠 Amazon SageMaker. (github.com)](https://github.com/aws/sagemaker-inference-toolkit)  
  
  <ul>
  
  Use [Jupyther Notebook](https://docs.aws.amazon.com/sagemaker/latest/dg/ex1-prepare.html)
     AWS -> SageMaker -> Applications and IDEs -> Notebooks -> Create notebook instance

  </ul>

S3 Bucket
S3 Bucket for Dataset with S3 Bucket
Reach using CLI Using high-level (s3) commands with the AWS CLI - AWS Command Line Interface (amazon.com)
Permission under Bucket Policy
    
Access authority: C:/Users/ccho/.aws/credentials and config  
  &emsp; To check your credential `> aws sts get-caller-identity`  
  &emsp; Token: AWS Developer Forums: The security token included in the ... (amazon.com)  
  &emsp;&emsp; `$ aws sts get-session-token --serial-number arn-of-the-mfa-device --token-code code-from-token`  
  &emsp;&emsp; `$ aws sts get-session-token`   
  &emsp;&emsp; `$ aws sts get-session-token help`  

#### DynamoDB  
[Introduction](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
    
    
Tools  
Pynt: creating stack  
Cloud Formation: showing stack(s) and it also changed by Region selection  


### 17. Image Processing  

Black and White image  
    (not Gray Scale)   
    Paint -> Save As -> Other Format -> Monochrome BitMap  

     Make similar color to one (for Filling in Gimp)  
         Overlay with simple color image with around 70% Opaque  
         Filling  
           

Raster vs Vector
There are two main type of image files: Raster and Vector. Raster images are created with pixel-based programs or captured with a camera or scanner. They are more common in general such as jpg, gif, png, and are widely used on the web. Vector graphics are created with vector software and are common for images that will be applied onto a physical product. Also used in CAD, engineering, and 3D graphics which we do not provide information nor services for.

 
 

 

 
 
The Haar wavelet (Haar Cascade for face detection)
In mathematics, the Haar wavelet is a sequence of rescaled "square-shaped" functions which together form a wavelet family or basis. The Haar sequence was proposed in 1909 by Alfréd Haar (Hungarian).   

Signal Processing
I/Q data basic

Geographic Information System
SML file?
Script written for ARC/INFO, an older DOS GIS program developed by ESRI; permits a subset of the language features of the Arc Macro Language (.AML files), which was used by ArcInfo WorkStation; used for building GIS applications for the ARC/INFO environment.

GIMP
Increase picture size: Layer to image size under Layer → fit canvas to layer under Image

### 24. Numpy:   
The first running vertically downwards across rows (axis 0), and the second running horizontally across columns (axis 1).  
Depth axis 0, column axis 1, row axis 2   
Or   
Depth axis 0, row axis 1, column axis 2  

Save Numpy matrxi to TXT file  
```
b = np.matrix(a)
np.savetxt("file", b)
```

 

PCL
Dependencies version should be matched, but for version 1.9 I had to use Boost 1.6.9. 
Point cloud reading - http://pointclouds.org/documentation/tutorials/reading_pcd.php#reading-pcd 

				
Word
Breaking links between Word and Excel 
I believe you should look under File, Info, Related Documents, Edit Links to Files.
This will give you capability to select multiple link and Break Links.

Excel
How to remove all Rows Containing Certain Data
1.	Select all of your data, including the data you wish to remove.
2.	 Press Ctrl F to open the Find and Replace window.
3.	Type the text that is contained in the row you wish to delete. For example if you need to delete rows with someone’s name, type that name in.
4.	Click the Find All button.
o	This will show a list of all cells containing the data you searched for below the search box.
5.	 Click on one of the results that appear below the search box, then press Ctrl A.
o	All results should be highlighted now. Also, if you notice on your spreadsheet, each cell containing what you searched for will be selected.
6.	Click the Close button on the Find and Replace window.
7.	Press Ctrl – to open the Delete window.
8.	Select the Entire Row option, and press the OK button.

    
### Atom
    
Code line count: using line-count package in Atom, Press ctrl-alt-shift-L (line-count:open) to open an editor page showing line counts broken down by file, directory, and file type for all files in the project.  
Ctrl+F - Search within a buffer  
Ctrl+Shift+F - Search the entire project  

Markdown Preview Ctrl+Shift+M    

Tab to space   
Ctrl + Shift + P on Windows/Linux) and search for "convert space" or "convert tab"   

Out of screen  
Alt + Space to open the context menu  
Press 'm' to select move  
Press any arrow key once  
Move your mouse (The misplaced window will follow your cursor.)  
Open a new file or project and close it again to save the new window state.  

    
### Eclipse  
    
New Project: File, New Project, C/C++, C++ Project  
Complier setting: File, Properties, C/C++ Build, Tool Chain Editor   
Make EXE: put compiler (C:\cygwin64\bin) in PATH, click CPP file, click Build icon  
Run EXE: some DLL (cygwin1.dll, cygstdc++-6.dll, cyggcc_s-seh-1.dll) needed in the folder   

External library (include and libraries…directory and file):   
https://codeyarns.com/2013/09/22/how-to-add-library-path-in-eclipse-cdt/ 
https://www.eclipse.org/forums/index.php/t/238028/  
Project icon, Properties  
Source file icon, Properties  

Compiler selection: File, Properties, C/C++ Build, Setting, Cygwin C++ Compiler, Dialect, Other dialect flags (or Language Standard)
https://github.com/p4lang/p4c/blob/master/docs/Eclipse-readme.md 
Skin: Window, Preference, General, Appearance

    
### Jupyter Notebook  

Close server: open new Terminal and jupyter notebook stop   
Jupyter to Python
```   
  $ pip install jupyter  
  $ pip install nbconvert  
  $ jupyter nbconvert testnotebook.ipynb --to python  
```
`$ ipython <Python code>`   
or   
"get_ipython" is available only if the IPython module was imported that happens implicitly if you run ipython shell (or Jupyter notebook).   
If not, the import will fail, but you can still import it explicitly with:  
`from IPython import get_ipython`

Python code to Jupyter Notebook  
```
pip install p2j  
p2j <Python code>  
```   
&emsp; set up remote a Jupyter Lab instance on FENNTI (or any remote computer) 
    
    ```
    ssh <remote-user>@<remote-host>
    jupyter lab --no-browser --port <port-number>

    # run in command prompt on your local machine (cmd.exe)
    ssh -N -L localhost:<local-port>:localhost:<remote-port> <remote-user>@<remote-host>



    ### Example for remote Jupyter Notebook
    # Local Machine
    ssh -p 5557 prelich@192.168.3.23

    # remote machine
    cd into project directory
    source venv/bin/activate
    jupyter lab --no-browser --port 8888   ### port 8888 is white listed

    # local machine
    ssh -p 5557 -N -L localhost:8887:localhost:8888 prelich@192.168.3.23
    ```
    
Clean up  
&emsp; Change the cell type to raw then back to code: Esc R Y will discard the output.
    
    
### 25. Ffmpeg
    
[Introduction](https://www.ostechnix.com/20-ffmpeg-commands-beginners/)   
`> ffplay -ss START -t $(( END - START )) audio.wav`    
`> ffplay -ss 00:06:13 -t 10 "C:\Users\ccho\Music\01 May 2017 System 1 SAMR_D4C6S1A_GroupName.mp3"`    

Move frame by frame  
&emsp; p, SPC:            pause  
&emsp; s     :            activate frame-step mode  

Extract image    
&emsp; `$ ffmpeg -i <input video> -vf fps=<fps> <output image>`  
&emsp; ex) `$ ffmpeg -i 250.avi -vf fps=30 250_%4d.jpg`  
&emsp; `$ ffmpeg -i <input video> -r 30 image2 <output image>`  

Screen cast:      
  &emsp; `ffmpeg -video_size 1920x1080 -framerate 30 -f x11grab -i :0.0 -c:v libx264 -preset ultrafast output.mp4`    
  &emsp; `> ffmpeg -f gdigrab -framerate 30 -i desktop output.mkv`  
  &emsp; `> ffmpeg -f gdigrab -framerate 30 -offset_x 10 -offset_y 20 -video_size 1920x1080 -show_region 1 -i desktop output.mkv`  
  &emsp; To grab the contents of the window named "Calculator":  
  &emsp; `> ffmpeg -f gdigrab -framerate 30 -i title=Calculator output.mkv`  
  &emsp; Use a DirectShow device: 
  &emsp; `> ffmpeg -f dshow -i video="screen-capture-recorder" output.mkv  

  &emsp; Game bar by Windows button with G key  
  &emsp; Works at Windows 10  
  &emsp; `> ffmpeg -f gdigrab -framerate 30 -offset_x 10 -offset_y 20 -video_size 1920x1080 -show_region 1 -i desktop output.mkv`  
  &emsp; `> ffmpeg -f gdigrab -framerate 30 -offset_x 0 -offset_y 0 -video_size 1920x1080 -show_region 1 -i desktop output.mp4` – looks like still conversion needed  


Convert  
  &emsp; Playable in Windows   
  &emsp; `> ffmpeg.exe -i "ocean with boat.mkv" -pix_fmt yuv420p "ocean with boat.mp4"`  
  &emsp; OGV → MP4 → MP4 for Windows (quality looks the same with skipping the first step)  
  &emsp; First, OGV → MP4   
  &emsp; `> ffmpeg -i .\input.ogv -c:v libx264 -preset veryslow -crf 22 -c:a libmp3lame -qscale:a 2 -ac 2 -ar 44100 output.mp4`   
  &emsp; or    
  &emsp; `ffmpeg -i input.ogv -c:v libx264 -preset veryslow -crf 22 -c:a aac -b:a 160k -strict -2 output.mp4`    

  &emsp; and then convert using `-pix_fmt yuv420p`       

  &emsp; Converting all files in the folder   
  &emsp; `> get-childitem *.ogv | %  {C:\other_program\ffmpeg\bin\ffmpeg.exe -i $_.FullName -c:v libx264 -preset veryslow -crf 22 -c:a acc -b:a 160k -strict -2 ("C:\Users\ccho\Videos\SANATA II\inference\original from nano\converted"  + "\" + $_.Name)}`

  &emsp; Cut    
  &emsp; `> ffmpeg -i movie.mp4 -ss 00:00:03 -t 00:00:08 -async 1 cut.mp4` 

    
### 26. Gstreamer
    
Test if installed correctly ([ref](https://gstreamer.freedesktop.org/documentation/tools/gst-launch.html?gi-language=c#diagnostic))  
Generate a null stream and ignore it (and print out details):   
    
    gst-launch-1.0 -v fakesrc num-buffers=16 ! fakesink   

Generate a pure sine tone to test the audio output:  

    gst-launch-1.0 audiotestsrc ! audioconvert ! audioresample ! osssink  

Generate a familiar test pattern to test the video output:   

    gst-launch-1.0 videotestsrc ! ximagesink  

Screencasting especially for Nvidia Nano  
`$ gst-launch-1.0 --eos-on-shutdown  ximagesrc show-pointer=true use-damage=false ! video/x-raw,framerate=30/1 ! videoconvert ! queue ! theoraenc ! mux. oggmux name=mux ! filesink location=screencast.ogv`  
USB camera reading  
`$ gst-launch-1.0 v4l2src device=/dev/video0 ! xvimagesink`  
Video file playing  

RTSP
  &emsp; [GStreamer example](https://gstreamer.freedesktop.org/documentation/tools/gst-launch.html?gi-language=c#network-streaming), [post on Github](https://gist.github.com/reinzor/812a1dadd62dcf2a309c9c99af92244f) and [post at StackOverflow](https://stackoverflow.com/questions/77405024/network-streaming-rtsp-but-no-display-in-receiving-side/77405617#77405617)  
  &emsp; Sending computer ([AirSim](https://github.com/Microsoft/AirSim/issues/892))    
  &emsp; `gst-launch-1.0 -v multifilesrc location=./IMG_7995.JPG loop=true       ! jpegdec ! videoconvert ! videoscale ! videorate ! video/x-raw,framerate=30/1 ! avenc_h263 ! h263parse ! rtph263pay pt=96 ! udpsink host=192.168.3.30 port=6000` 192.168.3.30 is receiving computer IP address  
    
  &emsp; Receiving computer    
  &emsp; `gst-launch-1.0 -v udpsrc port=6000 ! application/x-rtp,encoding-name=H263 ! rtph263depay ! h263parse ! avdec_h263 ! queue ! xvimagesink`     
  &emsp; `gst-launch-1.0 -v udpsrc address=192.168.3.36 port=6000 ! application/x-rtp,encoding-name=H263 ! rtph263depay ! avdec_h263 ! queue ! autovideosink` (IP address is optional)    

    
### 27. Mathematics
    
A multiplication symbol (×) inside a circle. This is called tensor product.
  
    
### 28. Algorithm  
    
Engineering design process: ask, imagine, plan, create, experiment, improve → ask…

Steady state Kalman filter: covariance is constant  
    Hoeffding's Covariance identity

    
### 29. Networking  
    
And when you point your browser to localhost:3000 (or alternatively http://127.0.0.1:3000/, where http://127.0.0.1 is your computer’s loopback address)
  &emsp; Port No: 3000
  &emsp; IP Address: 127.0.0.1

ARINC 664 is from IPv4 packet   
  &emsp; IPv4 Simulation (in C++): Libpcap, PacketDrill   
Serial port (UART)     
HDMI (frame buffer) 

Interface name 
  &emsp; For main router  
  &emsp; `$ ip route list | grep default | awk '{print $5} '`
  &emsp;&emsp; All names   
  &emsp;&emsp; `$ ls /sys/class/net`

The intensity of a sound in decibels is 10 log10 (S1/S2), where S1 and S2 are the intensity of the two sounds; i.e., doubling the intensity of a sound means an increase of a little more than 3 dB. In ordinary usage, specification of the intensity of a sound implies a comparison of the intensity of the sound with that of a sound just perceptible to the human ear. For example, a 60-dB, or 6-bel, sound, such as normal speech, is six powers of 10 (i.e., 106, or 1,000,000) times more intense than a barely detectable sound, such as a faint whisper, of 1 dB.

Here are some other 5G frequency ranges (called multi-layer spectrum):
•	C-band: 2–6 GHz for coverage and capacity.
•	Super Data Layer: Over 6 GHz (e.g., 24–29 GHz and 37–43 GHz) for high bandwidth areas.
•	Coverage Area: Below 2 GHz (like 700 MHz) for indoor and broader coverage areas.

5G Spectrum Usage by Carrier
Not all service providers use the same frequency band for 5G. Like we mentioned above, there are advantages and disadvantages to using any part of the 5G spectrum.
•	T-Mobile: Uses use low-band spectrum (600 MHz) as well as 2.5 GHz spectrum. Sprint has been merged with T-Mobile and claimed to have more spectrum than any other carrier in the US, with three spectrum bands: 800 MHz, 1.9 GHz and 2.5 GHz.
•	Verizon: Their 5G Ultra Wideband network uses millimeter waves, specifically 28 GHz and 39 GHz.
•	AT&T: Uses millimeter wave spectrum for dense areas and mid and low-spectrum for rural and suburban locations.
OpenFlow
Introduction

OpenFlowSwitch
OpenVSwitch

### Hardware

Kernel  

  <ul>

  [/proc/cmdline → /boot](https://superuser.com/a/462738/902063) to see what software called during booting time    
or `$ hostnamectl` or `$ uname -r` or `$ cat /proc/version`  

  &emsp; Open /etc/default/sysstat using your favorite file editor and change ENABLED="false" to ENABLED="true" 
  &emsp; More details about “sar” command: [Isuru Perera](https://medium.com/@chrishantha/linux-performance-observability-tools-19ae2328f87f) and [Report using SAR](https://www.linuxtechi.com/generate-cpu-memory-io-report-sar-command/)    
  &emsp; &emsp; [Monitoring System Activities (sar)](https://docs.oracle.com/cd/E19455-01/805-7229/6j6q8svhc/index.html)  
  &emsp; &emsp; CPU utilization: `sar -u`  

  [Looking at the Linux kernel with "reverse maps"](https://www.jwhitham.org/2016/01/looking-at-linux-kernel-with-reverse.html)  
  &emsp; [Linux kernel](https://www.kernel.org/)  
  &emsp; [git repositories](https://git.kernel.org/)  
  &emsp; example of [PowerPC kernel](https://github.com/jwhitham/ppc_linux/blob/rvs_linux/arch/powerpc/kernel/head_fsl_booke.S)  
  </ul>

Server and workstation  
Function: Servers are software and hardware that store data, manage network resources, and fulfill client requests. Workstations are laptops and PCs that quickly perform complex, technical tasks such as digital content creation and detailed analysis. The parts in a server are built to handle concurrent tasks more smoothly versus performing singular tasks faster, and with more error correction.

Hardware specification
RAM: $ less /proc/meminfo OR $ cat /proc/meminfo
Temperature 
ASHRAE recommends that facilities should not exceed these guidelines. Servers should be kept between 89.6 degrees F and 59 degrees F (15 ~ 32 C).

Linux  
Debian (Ubuntu)  
  &emsp; `$ cat /sys/class/thermal/thermal_zone*/temp` millidegree Celsius

  &emsp; `$ paste <(cat /sys/class/thermal/thermal_zone*/type) <(cat /sys/class/thermal/thermal_zone*/temp) | column -s $'\t' -t | sed 's/\(.\)..$/.\1°C/'` – to nice Celsius   
RHEL (CentOS)  
  &emsp; `sensors` if not `sudo yum install lm_sensors` - still in Celsius


    
Nvidia VGA card  
CUDA Driver installation   
(1) `$ ubuntu-drivers devices`
  
(2) `$ sudo apt install <recommended driver from above>`  
    Please, don’t go cutting edge, the latest version of driver…   
Driver and Ubuntu kernel have a match as well       

CUDA Driver and Hardware
Windows
Nvidia Control Panel - System Information – Components - NVCUDA64.DLL
Nvidia Control Panel -> Workstation -> View System Topology -> Driver version and search in the Internet (like Data Center Driver for Windows | 452.39 | Windows 10 64-bit | NVIDIA) to matched CUDA toolkit version

Linux
    
   `$ lsmod | grep nvidia lsmod` is LiSt kernel MODule

  <ul>

  [example of printer driver installation](https://developers.hp.com/hp-linux-imaging-and-printing/install/manual/distros/ubuntu)   

  </ul>

To see Nvidia GPU hardware spec like model
   
   ``` 
   $ lspci | grep VGA to find memory address
   $ lspci -v | grep -A7 VGA
   $ lspci -v | grep -A7 Audio
   $ lspci -v -s <memory address> like $ lspci -v -s 65:00.0
   ```
    
JetPack version      
  &emsp; at "/etc/apt/sources.list.d/nvidia-l4t-apt-source.list"  
  &emsp;&emsp; You will see like deb https://repo.download.nvidia.com/jetson/common r32.4 main  
  &emsp; `apt-cache show nvidia-jetpack`  

Agile Software Development  
  &emsp; Backlog: Office 365 --- Planner --- New plan (one left menu)   
  &emsp; Scope, analysis/software requirement, design, development, testing, pilot & deployment

Realtime Operating Systems (RTOS)  

  <ul> 
 
  Architecture: Event driven     
  Design: Hierarchy state machine     
  One message queue and each super loop put message in the queue and without waiting back to the loop   
  Resource sharing is highest possible level: minimize Mutex and Semaphore   
  &emsp; More Ragana than Spaghetti codes
 
  </ul>   
