1) Install python if you don't have it already. (Make sure to install version 3.6 or later)
2) Install java also if you don't have it
3) Install and setup mongodb you can do so here.
```
Windows: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/
Linux: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
Others: There is a list at the top of the page. (https://docs.mongodb.com/manual/tutorial/)
```
4) You're going to need a Spotify api key for the music module.
```
You should be able to get one here. https://developer.spotify.com/web-api/
```
5) Clone the repo
```sh
git clone https://github.com/JonnyBoy2000/Kira-Public
```
6) Move into the bots directory
```sh
cd Kira-Public
```
7) Install requirements
```sh
sudo python3.6 -m pip install -r requirements.txt
```
8) Rename `config_exmaple.yml` to `config.yml` and set prefix as the prefix you want, and token as your bots token.
```sh
mv config_exmaple.yml config.yml
```
9) Run this command to download the Lavalink.jar file.
```sh
cd Lavalink && wget https://github.com/Frederikam/Lavalink/releases/download/3.2.0.3/Lavalink.jar
```
10) Start a screen session, press enter, and type the following command to startup the Lavalink server for music.
```sh
screen
(press enter)
sudo java -jar Lavalink.jar
```
11) Disconnect from the screen session by pressing ctrl+A+D
12) Now you should be able to run the bot! Just type the following command! 
```sh
cd .. && python3.6 kira.py