## Pack your plugins and release

Example Folder: `./Source/Plugin-Example/`

1. Update version number in [config.json](https://github.com/hereappdev/Here-Plugins/wiki/Create-You-Own-Custom-Plugins-for-Here#configjson) file.

```xml
"version": "1.0.1"
```

2. Update version number in [appcast.xml](https://github.com/hereappdev/Here-Plugins/wiki/Create-You-Own-Custom-Plugins-for-Here#configjson) file -> `sparkle:version="1.0.1"`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <rss xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle" xmlns:dc="http://purl.org/dc/elements/1.1/" version="2.0">
    <channel>
        <item>
        <enclosure url="https://plugins.herecdn.com/downloads/Empty-Trash.hereplugin" sparkle:version="1.0.1"/>
        </item>
    </channel>
</rss>
```

3. Export your plugin into .hereplugin file.

<img width=50% src=https://user-images.githubusercontent.com/46374620/88453561-b5498080-ce9a-11ea-8da8-761dea631fd5.png>

4. Now you can release `Plugin-Example.hereplugin`

## Submit Your Plugins into Offical Github Repo

### Add your plugin info into [all.json](https://github.com/hereappdev/Here-Plugins/blob/master/all.json)
https://github.com/hereappdev/Here-Plugins/blob/master/all.json

Example:

```json
{
    "name": "App Center Analytics",
    "identifier": "app.here.appcenteranalytics",
    "description": "Show analytics from Visual Studio App Center",
    "createdBy": "Here",
    "website": "https://here.app",
    "repository": "https://github.com/hereappdev/Here-Official-Plugins/tree/master/source/App-Center-Analytics",
    "labels": ["productivity", "analytics"],
    "releases": [
        {
            "tags": false,
            "download": "https://github.com/hereappdev/Here-Official-Plugins/raw/master/downloads/App-Center-Analytics.hereplugin",
            "hereVersion": "1.0.1"
        }
    ]
},
```

Now, you can do whatever changes you want to.
