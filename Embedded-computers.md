***

You'll need to download your Binary key from your Spotify [application keys](https://devaccount.spotify.com/my-account/keys/), and transfer your `spotify_appkey.key` to your home directory.

### Raspberry Pi

```sh
wget -q -O - https://apt.mopidy.com/mopidy.gpg | sudo apt-key add -
sudo wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list
sudo apt-get update
sudo apt-get -y install libasound2-dev libspotify-dev
sudo npm -g install twitspot
twitspot
```
