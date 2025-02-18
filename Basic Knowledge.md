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
**Step1**: 
Install the `Remote - SSH` extension in vscode. You can find it by searching `Remote - SSH` in the extension marketplace.

**Step2**:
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



## Connect to GitHub Using SSH Keys

> Refering to the github official guide: [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

**Step1: Generate new SSH Key**

Login to your HPC, and type:

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

(Replace "your_email@example.com" with your own github account email)

Then, You will be prompted:
```
> Enter a file in which to save the key ($HOME/.ssh/id_ed25519):
```

Press `Enter` to use the defualt key path of `$HOME/.ssh/id_ed25519`, or you can type your own desired path.

Now if you go to folder `~/.ssh`, you may find files `id_ed25519` and `id_ed25519.pub`, which are your generated ssh keypair.



**Step2: Add Private SSH Key in HPC** 

First, start a ssh-agent

```
eval "$(ssh-agent -s)"
```

Second, add your ssh key

```
ssh-add ~/.ssh/id_ed25519
```

In our case, the ssh key is the default `~/.ssh/id_ed25519`, if you didn't use the default path at **step1**, then replace it with your own desired path.



**Step3: Add Public SSH Key to your GitHub**

We assume that you've already got a github account.

First, print out your public ssh key using:

```
cat ~/.ssh/id_ed25519.pub
```

Copy the content in `~/.ssh/id_ed25519.pub`

Then, login to Github -> Click your profile on the top right corner -> Go to **Settings** -> Click on **SSH and GPG keys** on the left side bar.

Now click the **<span style="color: blue">New SSH Key</span>** button, paste your public ssh key into **Key** section, and type whatever you like in **Title** section.

Finally, check the permission to Read/write if applicable.

:tada: Congratulations! Your've logged in to GitHub on Greene HPC!


***
**Now that you understand the basic of HPC. <br>
Move on to the [[Quick Start|Lazy Launcher]] guide to get your python code running. <br>
Or check the [[Manual Setup|Manual Setup]] guide to set up your own conda and singularity environment.**
