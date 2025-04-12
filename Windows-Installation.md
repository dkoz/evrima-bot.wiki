## Requirements
> These are required
* [Python 3.12.x](https://www.python.org/downloads/release/python-31210/)
* [Github](https://gitforwindows.org/)

## Windows Setup
If `python` from my instructions does not work, try `py` for the commands.

1. Open Windows Powershell and create the new directory.
```
mkdir c:/evrima-bot; cd c:/evrima-bot
```
2. Clone the repository and install the requirements.
```
git clone https://github.com/dkoz/evrima-bot; cd evrima-bot
python -m pip install setuptools
python -m pip install -r requirements.txt
```
3. Configure the env variables with your bots information.
```
copy .env.example .env
notepad .env
```
4. Start the bot
```
python main.py
```