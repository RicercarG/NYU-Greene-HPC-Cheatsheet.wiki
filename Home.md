# Basic Knowledge

The elementary but essential knowledge you need to know before using HPC
* [[Prerequisits|Basic Knowledge#prerequisits]]
* [[Access HPC|Basic Knowledge#access-hpc]]
* [[HPC File System|Basic Knowledge#hpc-file-system]]
* [[Connect to GitHub Using SSH Keys|Basic Knowledge#connect-to-github-using-ssh-keys]]

# Setup Environment for Python

* 🌟[[Quick Start for Conda Environment|Lazy Launcher]] <- Check this if you just want to get your python code running
* [[Manual Setup|Manual Setup]]

# Trouble Shooting
* [[How can I quit python/singualrity/runtime?|Trouble Shooting#how-can-i-quit]]
* [[How can I jump back when kicked off by accident?|Trouble Shooting#how-can-i-jump-back-when-kicked-off-by-accident]]
* [[Could not open singularity environment|Trouble Shooting#could-not-open-singularity-environment]]
* 🔥[["Man-In-The-Middle" Warning|Trouble Shooting#man-in-the-middle-warning]]
* [[Disk quota exceeded|Trouble Shooting#disk-quota-exceeded]]
* 🔥[[Could not login server through vscode|Trouble Shooting#could-not-login-server-through-vscode]]
* [[Out of Memory Error|Trouble Shooting#out-of-memory-error]]
	* [[Check GPU Status|Trouble Shooting#check-gpu-status]]
	* [[Check CPU Status|Trouble Shooting#check-cpu-status]]
* [[Some linux commands could not be executed|Trouble Shooting#some-linux-commands-could-not-be-executed]]
* [[SSL Certificate Error|Trouble Shooting#ssl-certificate-error]]
* [[Lazy Launcher Script Related|Trouble Shooting#lazy-launcher-script-related]]

(Legend: 🔥 Stands for Frequently Asked by Beginners)

# Advanced Topics
<!-- * [[Useful Tricks|Useful Tricks]] -->
* [[Setup ssh key pairs|Useful Tricks#setup-ssh-key-pairs]]
* [[Bash Alias (shortcuts)|Useful Tricks#bash-alias-shortcuts]]
* [[Some Useful Linux Commands|Useful Tricks#some-useful-linux-commands]]
* [[Sharing Your Files with Other HPC Users|Useful Tricks#sharing-your-files-with-other-hpc-users]]
* [[Sending Files Across Devices|Useful Tricks#sending-files-across-devices]]
* [[AWS S3 Connection|Useful Tricks#aws-s3-connection]]
* [[Access through iPad|Useful Tricks#access-through-ipad]]

# Important updates
- [2024.6.13] The file structure has undergone a significant change. Now you can clone the entire repo. **If you have used this cheatsheet before, please first remove `chsdevice.sh` and `chslauncher.sh` on your hpc. Then follow the updated wiki instruction to setup your environment.** New features are as following:
	- The new file structure is more organized and easier to maintain.
	- A new run_setup.sh script is added to help you setup `~/.bashrc` file automatically.
	- Added options for H100 GPU and cuda 12.1

- [2024.4.7] Bug fix for handling conda installation failure in Lazy Launcher. Check [[ this part of troubleshooting|Trouble Shooting#conda-environment-installation-failed ]] for detail.