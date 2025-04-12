## Requirements
- Python 3.12

## Linux Setup
1. Create a new user and switch to it.
```
sudo adduser evrimarcon
su - evrimarcon
```
2. Clone the Arkon bot repository with the following commands
```
git clone https://github.com/dkoz/evrima-bot
cd evrima-bot
```
3. Now you need to create a virtual env and install the requirements.
```
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```
4. Configure the environment variables.
```
cp .env.example .env
nano .env
```
5. Now run the bot.
```
python main.py
```

## Setting up auto-restart using systemd
1. Create a service file.
```
sudo nano /etc/systemd/system/evrima.service
```
2. Paste the following contents and save the file.
Shortcuts: `ctrl+o` and hit enter, then `ctrl+x` to exit.
```
[Unit]
Description=Evrima Bot
After=network.target

[Service]
User=evrimarcon
Group=evrimarcon
WorkingDirectory=/home/evrimarcon/evrima-bot
ExecStart=/home/evrimarcon/evrima-bot/venv/bin/python -u main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
3. Reload systemd configuration.
```
sudo systemctl daemon-reload
```

4. Enable the service, then start it.
```
sudo systemctl enable evrima.service
sudo systemctl start evrima.service
```

5. Then check the status of the Evrima bot or journal logs.
```
sudo systemctl status evrima.service
sudo journalctl -eu evrima.service
```

