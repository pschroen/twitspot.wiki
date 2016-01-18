***

For production use and installation on embedded computers it's recommended to instead use [node-spotify](https://github.com/pschroen/node-spotify) and make use of [libspotify](https://developer.spotify.com/technologies/libspotify/).

You'll need to download your Binary key from your Spotify [application keys](https://devaccount.spotify.com/my-account/keys/).

### OS X

There are many methods of installing `libspotify` on OS X but the simplest so far is with [Homebrew](http://brew.sh/). Note you'll also need Xcode and the command line tools installed before installing Homebrew.

```sh
xcode-select --install
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install homebrew/binary/libspotify
sudo ln -s /usr/local/opt/libspotify/lib/libspotify.12.1.51.dylib /usr/local/opt/libspotify/lib/libspotify
```

Install the [libspotify branch](https://github.com/pschroen/twitspot/tree/libspotify) of twitspot.

```sh
sudo npm -g install https://github.com/pschroen/twitspot/archive/libspotify.tar.gz
mv ~/Downloads/spotify_appkey.key .
twitspot
```
