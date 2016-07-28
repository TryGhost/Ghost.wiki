<div class="markdown-body">
      <p>The following document covers the entire process of setting up an EC2 instance and deploying Ghost. This is broken down into 3 stages:</p>

<ol>
<li><a href="Deploy-Ghost-to-EC2#how-to-setup-an-ec2-instance">How to setup an EC2 instance</a></li>
<li><a href="Deploy-Ghost-to-EC2#configuring-ec2-for-ghost">Configuring EC2 for Ghost</a></li>
<li><a href="Deploy-Ghost-to-EC2#deploying-ghost-to-ec2">Deploying Ghost to EC2</a></li>
</ol>

<p>If you already know what you are doing and are just looking for the configure and deploy scripts you can find them here:</p>

<ul>
<li><a href="https://gist.github.com/ErisDS/3d7b5e2731f56f8617f8">configure</a></li>
<li><a href="https://gist.github.com/ErisDS/6f32e9b75d08a1c81f9b">deploy</a></li>
</ul>

<h2>
<a id="user-content-how-to-setup-an-ec2-instance" class="anchor" href="#how-to-setup-an-ec2-instance" aria-hidden="true"><span class="octicon octicon-link"></span></a>How to setup an EC2 instance</h2>

<ol>
<li>Create an AWS account if you don't already have one. This requires you to login to <a href="http://aws.amazon.com/">http://aws.amazon.com/</a> with your amazon username and password, and then enter credit card details. You shouldn't have to pay anything - we'll use a micro instance which is in the free tier.</li>
<li>Navigate through "My Account/Console" &gt; "AWS Management Console" &gt; "EC2", or just click here: <a href="https://console.aws.amazon.com/ec2/v2/home?region=us-west-2">https://console.aws.amazon.com/ec2/v2/home?region=us-west-2</a>
</li>
<li>Configure your default security group to have ssh, http, and https for all incoming IPs (don't forget to press apply at the end): <a href="http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-security-group.html">http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-security-group.html</a>
<img src="https://camo.githubusercontent.com/9e39c08b589447b95c873f1102e3f1bdd2470877/687474703a2f2f692e696d6775722e636f6d2f573049685737782e706e67" alt="Security Group Settings" data-canonical-src="http://i.imgur.com/W0IhW7x.png">
</li>
<li>Get your key (.pem file) and save it in ~/.ssh <a href="http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-create-key-pair.html">http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-create-key-pair.html</a>
</li>
<li> Hit "Launch Instance"

<ul>
<li>use the classic wizard</li>
<li>choose Ubuntu Server 12.04.2 LTS</li>
<li>change nothing on the Launch Instances, Advanced Instance Options, or Storage Device Configuration screens</li>
<li>on the Key-Value screen, enter a sensible name value</li>
<li>on the Key Pairs screen, choose the Key Pair you setup and saved earlier</li>
<li>on the Security Groups screen, choose the default security group that you updated earlier</li>
<li>Hit Launch! You should now have an ec2 instance. You should have a public DNS something like <code>ec2-xx-xxx-xx-xx.[region].compute.amazonaws.com</code>. Your username will be <strong>ubuntu</strong>
</li>
</ul>
</li>
<li>Check everything is ok by sshing to the ec2 instance with the following command, and then exit

<ul>
<li> <code>ssh -i ~/.ssh/[yourkeyfile].pem ubuntu@ec2-xx-xxx-xx-xx.[region].compute.amazonaws.com</code>
</li>
<li>if you get the "WARNING: UNPROTECTED PRIVATE KEY FILE!" alert, you may have to make the .pem file read-only by running this in ~/.ssh: <code>chmod 400 [yourkeyfile].pem</code>
</li>
<li>or you may have to include your username: <code>ssh -l [yourusername] -i ~/.ssh/[yourkeyfile].pem ubuntu@ec2-xx-xxx-xx-xx.[region].compute.amazonaws.com</code>
</li>
</ul>
</li>
</ol>

<h2>
<a id="user-content-configuring-ec2-for-ghost" class="anchor" href="#configuring-ec2-for-ghost" aria-hidden="true"><span class="octicon octicon-link"></span></a>Configuring EC2 for Ghost</h2>

<ol>
<li>Save the <a href="https://gist.github.com/ErisDS/3d7b5e2731f56f8617f8">config script</a> somewhere on your machine which is easy to find.</li>
<li>Send the config file to ec2 with the following command:

<ul>
<li> <code>scp -i ~/.ssh/[yourkeyfile].pem /path/to/ghost-ec2-config.sh ubuntu@ec2-xx-xxx-xx-xx.[region].compute.amazonaws.com:~/</code>
</li>
</ul>
</li>
<li>ssh into the ec2 instance again</li>
<li>run:

<ul>
<li><code>sudo chmod u+x ghost-ec2-config.sh</code></li>
</ul>
</li>
<li>run:

<ul>
<li><code>sudo ./ghost-ec2-config.sh</code></li>
</ul>
</li>
<li>create a file in /var/www/index.js - I used the default node.js hello world code: <a href="http://nodejs.org/#column1">http://nodejs.org/#column1</a>
</li>
<li>navigate to your ec2 in a browser (ec2-xx-xxx-xx-xx.[region].compute.amazonaws.com) and you should see "Hello World"</li>
</ol>

<h2>
<a id="user-content-deploying-ghost-to-ec2" class="anchor" href="#deploying-ghost-to-ec2" aria-hidden="true"><span class="octicon octicon-link"></span></a>Deploying Ghost to EC2</h2>

<ol>
<li>You will need an empty directory somewhere on a machine with the following pre-requisites:

<ul>
<li>git cli installed with a github ssh key setup</li>
<li>grunt-cli intalled globally (<code>npm install -g grunt-cli</code>)</li>
<li>ruby, ruby sass and ruby bourbon installed</li>
<li>your .pem saved in ~/.ssh, you can also ask for the .pem for deploying to ghost servers </li>
</ul>
</li>
<li>Save the <a href="https://gist.github.com/ErisDS/6f32e9b75d08a1c81f9b">ghost-deploy.sh</a> script in your empty directory</li>
<li>Run the script. It takes a number of arguments:

<ul>
<li>
<code>-f | --fork [TryGhost]</code>   - which fork of Ghost to deploy. </li>
<li>
<code>-r | --refspec [master]</code>  - which refspec (branch, tag, commit) to deploy. </li>
<li>
<code>-s | --server [test1]</code>    - which server to deploy to. Options are staging, next or your own ec2 specified by the unique number and region like "ec2-54-214-216-43.us-west-2"</li>
<li>
<code>-p | --pem [ghostdeploy]</code> - name of the pem file to use to authenticate</li>
<li>
<code>-c | --clean [false]</code>     - delete the clone after deploying</li>
</ul>
</li>
</ol>

<p>E.g. 
<code>./ghost-deploy.sh --server ec2-54-218-37-106.us-west-2 --pem ec2key</code> would deploy TryGhost master to my own ec2 instance with my key</p>

<p><code>./ghost-deploy.sh --server staging</code> would deploy the latest master to staging, providing I have the ghostdeploy.pem file for the ghost servers in .ssh</p>

<p><code>./ghost-deploy.sh --fork ErisDS --refspec my-branch --server test1 --clean</code> would deploy my-branch from my own fork to the test1 server and then delete the local clone on my machine, providing I have the ghostdeploy.pem file for the ghost servers in .ssh</p>

<p>4. <strong>FINALLY</strong> After running the script, you will need to ssh to your ec2 instance and run <code>sudo restart ghost</code>. I am currently working on finding a way to do this as part of the deploy script.</p>

<h2>
<a id="user-content-casper" class="anchor" href="#casper" aria-hidden="true"><span class="octicon octicon-link"></span></a>Casper</h2>

<p>If you want to deploy a different branch of casper... or want a template for deploying your own them, see the <a href="https://gist.github.com/ErisDS/1866c7a1914c93a31a6c">casper deploy script</a></p>

<h2>
<a id="user-content-redeploying" class="anchor" href="#redeploying" aria-hidden="true"><span class="octicon octicon-link"></span></a>Redeploying</h2>

<p>Re-deploying should simply be a case of re-running the deploy scripts... <a href="Updating-Deployed-Ghost-Instances">more instructions here</a></p>

    </div>