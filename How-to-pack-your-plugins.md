# How to pack your plugins

1. Update version number in `config.json` file

    ```
    "version": "1.0.0"
    ```
1. Update version number in `appcast.xml` file

    ```
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <rss xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle" xmlns:dc="http://purl.org/dc/elements/1.1/" version="2.0">
    <channel>
        <item>
        <enclosure url="https://github.com/hereappdev/Here-Plugins/blob/master/source/app.here.emptytrash.js.hereplugin" sparkle:version="1.0.0"/>
        </item>
    </channel>
    </rss>
    ```

1. Run `pack.rb` script

    ```
    ruby pack.rb -p ./source/app.here.emptytrash
    ```

1. You're all set!

````
ruby pack.rb -help
    -a, --all                        Pack all plugins
    -p, --Plugin path                Plugin path to be packed
    -h, --help                       Display this screen
    -v, --[no-]verbose               Run verbosely
````