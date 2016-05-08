***

By default tracks are posted to your Hashmusictag page at [twitspot.io](http://twitspot.io/), alternatively you can host your own server or run locally with the [Headless](https://headless.io/) framework in a [Motherless configuration](https://github.com/pschroen/headless/wiki/Motherless-configuration).

```sh
cd headless-stable
curl -L -s https://github.com/pschroen/twitspot/archive/master.tar.gz | tar xvzf - --strip=3 -C users/<user>
npm install twit
```

Return to your Headless login page, before running the server you'll need to specify your `twit` configuration, add the following to your *Ghost* or *Shell* config.

```json
...
    "twitspot": {
        "port": 3000,
        "hashmusictag": ""
    },
    "twitter": {
        "consumer_key": "<consumer key>",
        "consumer_secret": "<consumer secret>",
        "access_token": "<access token>",
        "access_token_secret": "<access token secret>"
    },
    "google": {
        "customsearch": {
            "search_engine_id": "<search engine id>",
            "key": "<key>"
        }
    }
...
```

Run the script named `twitspot` from your *Scripts* *List*. Visit `http://<ip address>:3000/` where you should see the twitspot website running, tweet with the Hashmusictag specified and get the party started! :)
