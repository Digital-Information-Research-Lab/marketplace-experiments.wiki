```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
conda create --name fake_news_env python=3.9
conda activate fake_news_env
conda install conda-forge::nodejs

ssh-keygen

sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

vi Caddyfile # edit caddyfile to add in details :443 and reverse-proxy :3000
sudo systemctl stop caddy
systemctl start caddy

git clone git@github.com:Digital-Information-Research-Lab/empirica-dev.git
cd empirica-dev/ && git checkout working-coasian  # change this to main when all code is merged

cd consumer_producer_marketplace/
cd client/ && npm i && cd ../server && npm i && cd ../ && empirica
empirica bundle 

sudo passwd # set password

sudo systemctl caddy start
```