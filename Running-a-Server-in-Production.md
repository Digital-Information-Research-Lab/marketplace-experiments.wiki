## Step 1 

Launch a compute cloud VM instance with the right operating system. In this case I tried out the default Debian environment you get when you set up a compute cloud instance. The "deploy a custom image" and then going to marketplace and finding Ubuntu 22.04 is the right way to go it seems.

### Screencaps

Set an instance name use your name so people know who launched it), select 4 vCPU and 8 GB RAM (you typically won't need more than this unless you are working on a human vs. human player marketplace in which case you will need 16GB RAM but only when you are deploying into production. For testing, always use an 8GB instance). I've shown the production instance below.

<img width="1393" alt="Screenshot 2025-03-15 at 9 07 21 PM" src="https://github.com/user-attachments/assets/671f7613-22cd-43a5-89f2-3f39efeca197" />

I go for Ubuntu 22.04 LTS as shown in the screenshots below 

<img width="995" alt="Screenshot 2025-03-15 at 9 15 50 PM" src="https://github.com/user-attachments/assets/b2130df1-7485-4abf-8783-d54ecfd6c467" />

You don't need a very large persistent disk so I stick with 10GB balanced persistent disk. But add an additional disk and network tags as shown below.
<img width="1432" alt="Screenshot 2025-03-15 at 9 07 46 PM" src="https://github.com/user-attachments/assets/110debfc-3e1d-45b3-a9ec-18d8b0a08052" />

We ideally want to take automated backups but because most of the people reading this will be using it for development, you should not need backups. This is purely for cost-optimization and avoiding backup management.

<img width="996" alt="Screenshot 2025-03-15 at 9 08 29 PM" src="https://github.com/user-attachments/assets/7c6e8197-a4e6-433b-a946-a2dc907e7cb3" />

The following images show where you need to modify your configurations so that you launch an Ubuntu OS and then add an additional disk to it in case you run out of space on the primary boot disk (this happens when your conda environment blows up or you have a lot of large files stored in your `~/.cache/` folder).

<img width="987" alt="Screenshot 2025-03-15 at 9 08 58 PM" src="https://github.com/user-attachments/assets/4e4601c2-de9e-46e4-9f26-93fdc3f62d4a" />

<img width="1001" alt="Screenshot 2025-03-15 at 9 08 47 PM" src="https://github.com/user-attachments/assets/038f4849-491f-4384-b375-11070e34c522" />

You will need some additional settings that will allow you to make firewall rules according to the instance type. You will also need to enable access to other cloud APIs for monitoring and other purposes so follow these carefully. The rules are already set up for you so all you need to do is ensure you tag your compute engine VM instance to apply the rule to your instance.

<img width="994" alt="Screenshot 2025-03-15 at 9 08 37 PM" src="https://github.com/user-attachments/assets/3b1ca6eb-0344-439a-b0c2-8a6ee8dbc9f1" />

<img width="1125" alt="Screenshot 2025-03-15 at 9 28 18 PM" src="https://github.com/user-attachments/assets/86d064f3-4166-40f8-ba00-41a6781c4081" />

## Step 2: Add an external disk to the machine

Note that I named my disk `disk-swapneel-production-instance`, also that I named my mount point, `swapneeldisk` while my username is `swapneelsmehta` so the instructions below need to be reformatted accordingly, based on your own system and naming choices!

Once launched, SSH into the instance, run `lsblk` to check if your persistent disks are attached to the machine. This will ensure all the installation of conda environment, python libraries, javascript libraries, and data that you gather from experimental runs, is all stored in a persistent disk so your machine can be deleted and a snapshot of your disk can still be available to attach and use elsewhere.

The 24GB persistent disk is the one we will use here.

```bash
lsblk  # list the block devices available on the machine
```

<img width="682" alt="Screenshot 2025-03-15 at 10 10 26 PM" src="https://github.com/user-attachments/assets/1660c6e1-4c23-4142-bfe8-28f912bab8ba" />


```bash
ls /dev/disk/by-id/   # list the disks available by their ID assigned at creation
```

```
google-disk-swapneel-production-instance
google-swapneel-production-instance
google-swapneel-production-instance-part1
google-swapneel-production-instance-part14
google-swapneel-production-instance-part15
```

```bash
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/google-disk-swapneel-production-instance
```

```
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done
Creating filesystem with 6291456 4k blocks and 1572864 inodes
Filesystem UUID: 062011b3-e02a-45b0-b3e6-f1a07e1f1711
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
        4096000

Allocating group tables: done
Writing inode tables: done
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done
```

```bash
sudo mkdir -p /mnt/disks/swapneeldisk    # make a mount point for the disk on the machine
sudo mount -o discard,defaults /dev/disk/by-id/google-disk-swapneel-production-instance /mnt/disks/swapneeldisk   # mount the disk
```

#### Note: Role Requirements

<img width="528" alt="Screenshot 2025-03-21 at 2 09 10 AM" src="https://github.com/user-attachments/assets/d7fc6359-d6af-449c-8a51-081bac73a8c2" />
You may need the compute storage admin role to write to the disk you have attached. Ask your cloud administrator to provide this to you.
See some troubleshooting links [here](), or [here](); though ultimately [this]() simple command is what saved me:

```bash
sudo chown -R swapneelsmehta /mnt/disks/swapneeldisk
```

## Note:

Remember that each time you shut down and restart your machine you will need to (1) reattach the disk (2) tell the system where to find conda!

```
lsblk  # right now under the MOUNT POINT column, you will not see any path to the disk because it's not mounted
sudo mount -o discard,defaults /dev/disk/by-id/google-disk-swapneel-production-instance /mnt/disks/swapneeldisk   # mount the disk
source ~/.bashrc  # this will reinitialize your conda installation that you had placed on the disk you just attached back to the instance in the command above
lsblk # list the disks again and you'll see it accessible at the mount point 
conda activate < env name >
```


## Step 3: Install conda on the attached disk and run the marketplace experiment

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
conda create --name fake_news_env python=3.9
conda activate fake_news_env
```

### Step 4: Install the most recent version of NodeJS (as of March 2025, anaconda and conda-forge don't provide the most recent versions necessary for Empirica to run)

```bash
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 22

# Verify the Node.js version:
node -v # Should print "v22.14.0".
nvm current # Should print "v22.14.0".

# Verify npm version:
npm -v # Should print "10.9.2".
```

#### Download the code by cloning the repository from github

`ssh-keygen` will allow you to generate an SSH key for adding to Github so that you can clone a private repository 

```
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
curl -fsS https://install.empirica.dev | sh
empirica upgrade # update to latest version otherwise you will face errors
```

```
sudo vi /etc/caddy/Caddyfile # edit caddyfile with superuser privileges to add in details 

:80 { 
    reverse_proxy :3000 
}
```

```
# sudo passwd # I don't think you need to do this; it sets a password for the gcp instance

sudo systemctl stop caddy # stop caddy if it's running
sudo systemctl start caddy

```
```
git clone git@github.com:Digital-Information-Research-Lab/empirica-dev.git
cd empirica-dev/ && git checkout working-coasian  # change this to main when all code is merged

cd consumer_producer_marketplace/
cd client/ && npm i && cd ../server && npm i && cd ../ && empirica
empirica bundle 
empirica serve < tar.zst filename >

```


## IP Address 

In order to link your Google Compute Engine VM IP address to https://game.truthmarket.com (or whatever URL you want to associate to it), you will need to request MVA to grant you access to his GoDaddy account and update the IP Address under DNS Settings for truthmarket.com. For now, Swapneel manages this.

<img width="1118" alt="Screenshot 2024-10-25 at 2 34 11 PM" src="https://github.com/user-attachments/assets/39e4c5be-f3a7-49c4-ac2c-322535234d8b">


## Troubleshooting

1. Caddyfile permissions: Your caddyfile needs to be readable by the caddy daemon and that means either you create a group and add caddy to it and set up permissions (you really should do this if you're running a production server) OR you set up open permissions `sudo chmod 755 Caddyfile` on your caddyfile and store it as `/etc/caddy/Caddyfile` since that's the location where caddy will directly lift the config from.

2. Killing an existing caddy process on your device: Sometimes caddy throws an error about not being able to bind to a port because an existing caddy process is already running. In that case use `ps aux | grep 'caddy'` to get the `pid` for the older caddy process that you need to kill. Then use `kill <pid>` to kill that process.

3. Installing the google cloud SDK and using the command line interface is much faster than using the visual navigation through [console.cloud.google.com](https://console.cloud.google.com).

```
    $ gcloud auth login
    $ gcloud config set project empirica-webserver-438421  # this project ID may change, always check the project you are in before setting this
    $ gcloud ssh <username>@<compute instance name>
```

Note: You may need to [add SSH key to a VM](https://cloud.google.com/compute/docs/connect/add-ssh-keys#gcloud) before you can SSH into it without being prompted for your password each time.
