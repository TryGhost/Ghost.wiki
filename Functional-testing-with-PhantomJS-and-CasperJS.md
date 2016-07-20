This is a [nice intro](http://dannycroft.co.uk/front-end-unit-testing-with-javascript/) to functional testing with [phantomjs](http://phantomjs.org/) & <strike>[casperjs](http://casperjs.org/)</strike> (**Note:** Casper.js is no longer used or required in Ghost).



## Installation

### Mac
This is super-duper simple using [Homebrew](http://brew.sh/)

`brew update && brew install phantomjs`

###Linux / Vagrant box

Use `wget` to fetch the correct archive from http://phantomjs.org/download.html

E.g. for 64-bit (find out which architecture you're on with `arch`)
* $ `wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2`
* $ `tar xvjf phantomjs-2.1.1-linux-x86_64.tar.bz2`
* $ `cd phantomjs-2.1.1-linux-x86_64`
* $ `ln -sf "$(pwd)"/bin/phantomjs /usr/local/bin/phantomjs` (may require sudo)

### Windows

As always, Windows is a little tricky

1. Download the zip from phantomjs: http://phantomjs.org/download.html
2. Unzip it to a safe/sensible location. I would recommend C:\phantomjs
3. Add `;C:\phantomjs` (or the correct path if you unzipped somewhere different) to the end of your PATH environment variable (the System one). If you're not familiar with finding your environment variables in Windows, [this should help](http://www.computerhope.com/issues/ch000549.htm).

## Running the tests

If you want automated testing, we've got a grunt task that has you covered. The following command will have you up and running:

####Test all
```
$ grunt test-all
```
####Test functional
```
$ grunt test-server
```
####Test client
```
$ grunt test-client
```

If you want to target a particular file or folder you can use:

```
$ grunt test:unit
$ grunt test:unit/filters_spec.js
```

Or for the client:
```
cd core/client && ember test -f "Acceptance: Settings - Navigation"
```

The [Grunt file](https://github.com/TryGhost/Ghost/blob/master/Gruntfile.js#L750) has further documentation on this.
