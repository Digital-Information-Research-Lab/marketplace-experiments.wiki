## Step 1 

Launch a compute cloud VM instance with the right operating system. In this case I tried out the default Debian environment you get when you set up a compute cloud instance. The "deploy a custom image" and then going to marketplace and finding Ubuntu 22.04 is the right way to go it seems.

### Screencaps
I go for Ubuntu 22.04 LTS as shown in the screenshots below 
<img width="970" alt="Screenshot 2024-08-11 at 7 43 43 PM" src="https://github.com/user-attachments/assets/b7506881-b37f-480c-a682-be8280a673fd">

Set an instance name use your name so people know who launched it), select custom 8 vCPU and 8 GB RAM (you typically won't need more than this unless you are working on a human vs. human player marketplace in which case you might need more).

You don't need a very large persistent disk so I stick with 10GB balanced persistent disk.

<img width="807" alt="Screenshot 2024-08-11 at 7 45 55 PM" src="https://github.com/user-attachments/assets/5e2d97b1-55cd-4f76-94da-46bb2986de57">
The above image shows where you need to modify your configurations so that you launch an Ubuntu OS.

You will need some additional settings that will allow you to make firewall rules according to the instance type. You will also need to enable access to other cloud APIs for monitoring and other purposes so follow these carefully.

<img width="1165" alt="Screenshot 2024-08-11 at 8 21 52 PM" src="https://github.com/user-attachments/assets/38e1480f-9f78-465b-9bc1-9dae511cb458">

Then once launched SSH into the instance.

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
conda create --name fake_news_env python=3.9
conda activate fake_news_env
conda install conda-forge::nodejs
```

## Step 2: 

`ssh-keygen` will allow you to generate an SSH key for adding to Github so that you can clone a private repository 

```
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
curl -fsS https://install.empirica.dev | sh
```

```
sudo vi /etc/caddy/Caddyfile # edit caddyfile with superuser privileges to add in details 

truthmarket.com { 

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

In order to link your Google Compute Engine VM IP address to https://game.truthmarket.com (or whatever URL you want to associate to it), you will need to request MVA to grant you access to his GoDaddy account and update the IP Address under DNS Settings for truthmarket.com

<img width="1118" alt="Screenshot 2024-10-25 at 2 34 11 PM" src="https://github.com/user-attachments/assets/39e4c5be-f3a7-49c4-ac2c-322535234d8b">


## Troubleshooting

1. Caddyfile permissions: Your caddyfile needs to be readable by the caddy daemon and that means either you create a group and add caddy to it and set up permissions (you really should do this if you're running a production server) OR you set up open permissions `sudo chmod 755 Caddyfile` on your caddyfile and store it as `/etc/caddy/Caddyfile` since that's the location where caddy will directly lift the config from.

2. Killing an existing caddy process on your device: Sometimes caddy throws an error about not being able to bind to a port because an existing caddy process is already running. In that case use `ps aux | grep 'caddy'` to get the `pid` for the older caddy process that you need to kill. Then use `kill <pid>` to kill that process.


