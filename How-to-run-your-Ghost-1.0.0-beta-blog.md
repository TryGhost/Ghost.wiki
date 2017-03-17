# How to run your Ghost beta blog

We will soon release the first beta version of Ghost 1.0.

**The beta version is still for development only.** 

But we would like to have as many people as possible testing the flow for and with us 🙃.

## Requirements

First of all, you need `Node.js` and `npm`. The easiest way to install both is via the [node version manager](https://github.com/creationix/nvm), otherwise look at the official [Node.js instructions](https://nodejs.org/en/download/package-manager/).

**Ghost 1.0 supports node >= 4.2.x and >= 6.5.x.**

Furthermore, your system needs a `c++` compiler. MacOSX users need [Xcode](https://developer.apple.com/xcode/) to be installed, Linux needs the [build essentials](https://wiki.ubuntuusers.de/GCC/).

## Ready for the Ghost-CLI?

```
npm install -g ghost-cli
```

## Install and start your blog
You have to run `ghost` within the directory you would like to install Ghost.
And it need's to be empty.

```
mkdir /path/to/your/blog      [e.g. /home/your-user/ghost /usr/local/ghost, /opt/ghost]
cd /path/to/your/blog
ghost install --development
```

## Start/Stop your blog
Command must be executed in your Ghost directory.

```
ghost ls                      [lists all running blogs]
ghost start --development
ghost stop  --development
```

## Logs
Command must be executed in your Ghost directory.

```
grunt ls                      [copy the $NAME of your blog]
grunt log $NAME
grunt log $NAME -f            [tails your logs]          
```

## Reconfigure your blog
Helpful, if you want to change your blog url or your database credentials.

Command must be executed in your Ghost directory.

```
ghost config --development
```

## Feedback
We are happy about any Feedback.

Please swing by our [slack channel](https://slack.ghost.org) or send a mail to dev@ghost.org.

## References

https://github.com/TryGhost/Ghost-CLI