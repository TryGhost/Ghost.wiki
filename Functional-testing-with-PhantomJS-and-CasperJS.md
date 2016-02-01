This is a [nice intro](http://dannycroft.co.uk/front-end-unit-testing-with-javascript/) to functional testing with [phantomjs](http://phantomjs.org/) & <strike>[casperjs](http://casperjs.org/)</strike>.

Note: Casper.js is no longer required.

## Installation

### Mac
This is super-duper simple using [Homebrew](http://brew.sh/)

#### Phantomjs:

`brew update && brew install homebrew/versions/phantomjs198`

If you are on OS X versions newer than Yosemite due to an upstream incompatibility you will need to run this instead:

npm install phantom phantomjs -g

###Linux / Vagrant box

#### Phantomjs:

Use `wget` to fetch the correct archive from http://phantomjs.org/download.html

E.g. for 64-bit (find out which architecture you're on with `arch`)
* $ `wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.8-linux-x86_64.tar.bz2`
* $ `tar xvjf phantomjs-1.9.8-linux-x86_64.tar.bz2`
* $ `cd phantomjs-1.9.8-linux-x86_64`
* $ `ln -sf "$(pwd)"/bin/phantomjs /usr/local/bin/phantomjs` (may require sudo)

### Windows

As always, Windows is a little tricky

#### Phantomjs:

1. Download the zip from phantomjs: http://phantomjs.org/download.html
2. Unzip it to a safe/sensible location. I would recommend C:\phantomjs
3. Add `;C:\phantomjs` (or the correct path if you unzipped somewhere different) to the end of your PATH environment variable (the System one). If you're not familiar with finding your environment variables in Windows, [this should help](http://www.computerhope.com/issues/ch000549.htm).

## Running the tests

If you want automated testing, we've got a grunt task that has you covered. The following command will have you up and running:

```
$ grunt test-functional
```

If you want to target a particular file or folder you can use:

```
$ grunt test-functional --target=client
$ grunt test-functional --target=client/app_test.js
```

The [Grunt file](https://github.com/TryGhost/Ghost/blob/master/Gruntfile.js#L750) has further documentation on this.

