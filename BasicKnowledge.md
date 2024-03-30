## Prerequisits
### Apply for NYU Greene HPC access
Just follow the [official guide](https://www.nyu.edu/life/information-technology/research-computing-services/high-performance-computing/high-performance-computing-nyu-it/hpc-accounts-and-eligibility.html#eligibility). If you are a NYU student, you do need a faculty sponsor to apply for an account.

### Basic Linux commands
The most frequently used liunx commands are covered in [Hammond Liu's HPC Notes](https://abstracted-crime-34a.notion.site/Basic-Command-e8c7524b71344c4aaede6786b451e83a).

If you want to learn more, there are lots of linux beginner guide online. Pick anyone you like, for example the cheat sheet from [GeeksforGeeks](https://www.geeksforgeeks.org/linux-commands-cheat-sheet/). Or just ask chatGPT, it knows everything.

### Vim
Vim is the default text editor in HPC. It's not mendatory, but learning vim will make life much easier. I personally recommend this [guide](https://github.com/iggredible/Learn-Vim?tab=readme-ov-file). You can also learn vim through playing a [video game](https://vim-adventures.com/)

### VS Code
One of the killer features in vscode is being able to connect to a remote server easily. Even though I'm a fan of sublime and zed, I turn to vscode when using HPC.


## Access HPC
### Option1: Connect through terminal
Open terminal app on your mac/windows/linux, and type
```
ssh <netid>@greene.hpc.nyu.edu
```
Replace `<netid>` with your own. You will be prompted to enter your password, which is the same as your nyu account. (Your password won't be shown on the screen, but it's still being typed in.) <br>
If you see your terminal prompt changes to `netid@log-n:~$`, then you are successfully logged in.


### Option2: Connect through vscode
#### Step1: 
Install the `Remote - SSH` extension in vscode. You can find it by searching `Remote - SSH` in the extension marketplace.

#### Step2:
Open command palette (using `F1`) and type `Remote-SSH: Connect to Host...`. You will see a list of hosts that you have connected to before. Click on `Add New SSH Host...`, then type in
```
<netid>@greene.hpc.nyu.edu
```
Replace `<netid>` with your own. You will be prompted to enter your password, which is the same as your nyu account.

## HPC File System
There are four main directories in HPC:
```
/home/$USER
/scratch/$USER
/archive/$USER
/vast/$USER
```
You can always check your quota usage by typing `myquota`.
### Home [space50GB/files30K]
This is where you will land when you log in. The quota is really small so you should not store your data here.

### Scratch [space5TB/files1M]
This is where you should store your data. You have a lot of space here, but be aware that the data will be deleted after 60 days if not used. Conda environment for python should be installed in singularity overlays, which is stored in scratch. You will know what it means later.

### Archive [space2.0TB/files20K]
This is where you can archive your large data. It's not often used.

### Vast [space2TB/files5M]
Another place to store your data, ideal for high I/O data that may bottleneck on the scratch file system. I don't use it personally.

***
**Now that you understand the basic of HPC. <br>
Move on to the [Quick Start](QuickStart.md) guide to get your python code running. <br>
Or check the [Manual Setup](MaunalSetup.md) guide to set up your own conda and singularity environment.**