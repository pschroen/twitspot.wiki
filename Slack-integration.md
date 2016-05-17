***

Bundled with twitspot is another [server script](https://github.com/pschroen/twitspot/blob/master/lib/headless/scripts/slackamp.js) you can use as a Slack integration, you can run the server with the [Headless](https://headless.io/) framework, and your Headless URL which you can enable in the *Mothership* section.


### `master` branch

```sh
cd headless-stable
curl -O -L https://github.com/pschroen/twitspot/archive/master.zip
unzip -j master.zip *slackamp.js -d users/<user>/apis
unzip -j master.zip *spotify.js *tidal.js -d users/<user>/scripts
rm master.zip
npm install fluent-ffmpeg
npm install lame
npm install speaker
npm install https://github.com/pschroen/node-spotify-web/archive/master.tar.gz
npm install https://github.com/pschroen/TidalAPI/archive/master.tar.gz
npm install twit
npm install wav
npm start
```


### `libspotify` branch

```sh
cd headless-stable
curl -O -L https://github.com/pschroen/twitspot/archive/libspotify.zip
unzip -j libspotify.zip *slackamp.js -d users/<user>/apis
unzip -j libspotify.zip *spotify.js -d users/<user>/scripts
rm libspotify.zip
npm install https://github.com/pschroen/node-spotify/archive/master.tar.gz
npm install twit
npm start
```


### Headless config

Return to your Headless login page, before running the server you'll need to specify your `twitspot` configuration, add the following to your *Ghost* or *Shell* config.

```json
...
    "amp": {
        "token": "<slack token>",
        "api": "<spotify or tidal>",
        "spotify_username": "",
        "spotify_password": "",
        "tidal_username": "",
        "tidal_password": "",
        "tidal_quality": "<high or lossless>",
        "twitter_consumer_key": "<twitter_consumer_key>",
        "twitter_consumer_secret": "<twitter_consumer_secret>",
        "twitter_access_token": "<twitter_access_token>",
        "twitter_access_token_secret": "<twitter_access_token_secret>",
        "google_search_engine_id": "<google_search_engine_id>",
        "google_key": "<google_key>",
        "twitspot": "<twitspot.io or localhost>",
        "hashmusictag": ""
    }
...
```

*Note that Twitter and Google are optional, your can use this script just with Slack if you like.*

Set the *APIs Lists Run mode* to `forever`, then *Run* the script named `slackamp` from your *APIs List*. You should see a JSON response of "Missing params", that means your integration URL is running and you can add it to your [Custom Integrations](https://slack.com/apps/manage).


### Slash Command

**Command**: /amp  
**URL**: https://&lt;user&gt;.headless.io/slackamp  
**Method**: POST  
**Token**: &lt;put your generated token into your amp config above&gt;  
**Customize Name**: Amp  
**Customize Icon**: &lt;upload or choose an icon&gt;  
*Autocomplete help text*  
**Description**: Play music  
**Usage hint**: [track, artist or both]  

Save your integration then test out your new /amp command in your channel!

*high fives* :)
