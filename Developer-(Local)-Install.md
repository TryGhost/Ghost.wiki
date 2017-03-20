# How to run your Ghost beta blog

Ghost master is currently an alpha build - that means it is under heavy, active development, things change a lot and are quite broken. We will soon release the first beta version of Ghost 1.0 for beta testing.

**The beta version is still for development only.** 

But we would like to have as many people as possible testing the flow for and with us 🙃.

## Requirements

First of all, you need `node` and `npm`. The easiest way to install both is via the [node version manager](https://github.com/creationix/nvm), otherwise look at the official [node instructions](https://nodejs.org/en/download/package-manager/).

**Ghost 1.0 supports node >= 4.2.x and >= 6.5.x.**

Furthermore, your system needs a `c++` compiler. MacOSX users need [Xcode](https://developer.apple.com/xcode/) to be installed, Linux needs the [build essentials](https://wiki.ubuntuusers.de/GCC/).

## Install Ghost-CLI

```
npm install -g ghost-cli
```

_Note:_ `npm i -g ghost-cli@latest` _will ensure the latest version, handy for an upgrade or if you're not sure if you already have it installed._


## Install and start your blog
You have to run `ghost` within the directory you would like to install Ghost.
And it need's to be empty.

<pre>
<b>mkdir /path/to/your/blog</b>
    e.g. ~/ghost or /home/your-user/ghost or /opt/ghost
<b>cd /path/to/your/blog</b>
    navigate to your Ghost folder
<b>ghost install local</b>
    will install and start your blog
</pre>

## Start/Stop your blog
Command must be executed in your Ghost directory.

<pre>
<b>ghost ls</b>
    lists all running blogs
<b>ghost start</b>
    start your blog
<b>ghost stop</b>
    stop your blog
</pre>

## Logs
Command must be executed in your Ghost directory.

<pre>
<b>ghost ls</b>
    Copy the Name of your blog
<b>ghost log $Name -f</b>
    Tails the log of your blog
</pre>

## Feedback
We are happy about any Feedback.

Please swing by our [slack channel](https://slack.ghost.org) or send a mail to dev@ghost.org.

## References

https://github.com/TryGhost/Ghost-CLI