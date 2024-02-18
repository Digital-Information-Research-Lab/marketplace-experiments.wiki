## Step 1 

Launch a compute cloud VM instance with the right operating system. In this case I tried out the default Debian environment you get when you set up a compute cloud instance. The "deploy a custom image" and then going to marketplace and finding Ubuntu 22.04 is the right way to go it seems.

Ubuntu 20.04

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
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
```

```
vi Caddyfile # edit caddyfile to add in details 
```
> truthmarket.com { 
> reverse-proxy :3000 
> }
```
sudo passwd # set password for the gcp instance

sudo systemctl stop caddy # stop caddy if it's running
sudo systemctl start caddy

```
```
git clone git@github.com:Digital-Information-Research-Lab/empirica-dev.git
cd empirica-dev/ && git checkout working-coasian  # change this to main when all code is merged

cd consumer_producer_marketplace/
cd client/ && npm i && cd ../server && npm i && cd ../ && empirica
empirica bundle 
```
