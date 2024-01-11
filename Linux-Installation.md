## Linux Guide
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
