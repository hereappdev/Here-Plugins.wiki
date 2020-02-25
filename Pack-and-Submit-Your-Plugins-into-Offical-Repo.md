## Pack your plugin into .hereplugin file.

`.hereplugin` is equal to `.zip`, you can rename and unzip .hereplugin file.

Pack Example: 

* Folder: `./Source/Plugin-Example/`
* Pack file `./Downloads/`**Plugin-Example.hereplugin**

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

3. Run `pack.rb` script for plugin `Plugin-Example`

```shell
ruby pack.rb -p ./source/Plugin-Example
```

4. Now you get new version of `Plugin-Example.hereplugin` under `./Downloads/`

----

````console
ruby pack.rb -help
    -a, --all                        // Pack all plugins
    -p, --Plugin path                // Plugin path to be packed
    -h, --help                       // Display this screen
    -v, --[no-]verbose               // Run verbosely
````

## Submit Your Plugins into Offical Github Repo

### 1. Creating a Fork

Fork [Here-Plugins](https://github.com/hereappdev/Here-Plugins) repo.

```shell
# Clone your fork to your local machine
git clone git@github.com:hereappdev/Here-Plugins.git
```


### 2. Keeping Your Fork Up to Date

```shell
# Add 'upstream' repo to list of remotes
git remote add upstream https://github.com/hereappdev/Here-Plugins.git

# Verify the new remote named 'upstream'
git remote -v
```

Whenever you want to update your fork with the latest upstream changes, you'll need to first fetch the upstream repo's branches and latest commits to bring them into your repository:

```shell
# Fetch from upstream remote
git fetch upstream

# View all branches, including those from upstream
git branch -va
```

Now, checkout your own master branch and merge the upstream repo's master branch:

```shell
# Checkout your master branch and merge upstream
git checkout master
git merge upstream/master
```

## Doing Your Work

```shell
# Checkout the master branch - you want your new branch to come from master
git checkout master

# Create a new branch named newfeature (give your branch its own simple informative name)
git branch newfeature

# Switch to your new branch
git checkout newfeature
```

Now, [Create You Own Custom Plugins for Here](https://github.com/hereappdev/Here-Plugins/wiki/Create-You-Own-Custom-Plugins-for-Here#configjson) whatever changes you want to.

## Submitting a Pull Request

https://github.com/hereappdev/Here-Plugins/pulls


