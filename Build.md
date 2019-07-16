Installation was carried out on Ubuntu 18.04 + RAM 512

Updatable packages and installed distributions:
<pre class="EnlighterJSRAW" data-enlighter-language="shell">apt update &amp;&amp; apt dist-upgrade</pre>
Java installation:
<pre class="EnlighterJSRAW" data-enlighter-language="shell">apt install -y openjdk-11-jre openjdk-11-jdk &amp;&amp; java -version</pre>
Create a directory for bot "telegramwallet", in the directory for the bot add a directory for storing keys Ethereum "ethereum/keystore":
<pre class="EnlighterJSRAW" data-enlighter-language="shell">mkdir -p /opt/telegramwallet/ethereum/keystore</pre>
In the directory for bot add the Json config file "/opt/telegramwallet/config.json"
<pre class="EnlighterJSRAW" data-enlighter-language="json">{"settings": {
        "bot":{
                "username": "telegram bot name",
                "token": "telegram bot token"
        },
        "proxy":{
                "active": false,
                "address": "0.0.0.0",
                "port": 0000,
                "type": "socks5"
        },
        "wallet":{
                "dir":"ethereum/keystore/",
                "password": ""
        },
        "node":{
                "url":"https://urlnode",
                "tokenaddress":"0x0"
        }
}
}</pre>
Next, install git and gradle for clone the repository and compile the bot
<pre class="EnlighterJSRAW" data-enlighter-language="shell">apt install -y git gradle</pre>
In directory for bot add temporary directory "tmp/" for buil
<pre class="EnlighterJSRAW" data-enlighter-language="shell">mkdir -p /opt/telegramwallet/tmp</pre>
Clone the repository and run the build:
<pre class="EnlighterJSRAW" data-enlighter-language="null">git clone https://github.com/EasyToken/Telegram-Wallet-Token-ERC20.git /opt/telegramwallet/tmp
cd /opt/telegramwallet/tmp &amp;&amp; gradle build
cp /opt/telegramwallet/tmp/build/libs/telegramwallet-1.0.jar /opt/telegramwallet/telegramwallet.jar
rm -r /opt/telegramwallet/tmp</pre>
To run the bot, enter the following command:
<pre class="EnlighterJSRAW" data-enlighter-language="shell">java -jar /opt/telegramwallet/telegramwallet.jar</pre>

***
## Script for auto build bot
Download [script](https://github.com/EasyToken/scripts/blob/master/telegramwallet/build.sh)

Command for start build:
<pre class="EnlighterJSRAW" data-enlighter-language="shell">
wget https://raw.githubusercontent.com/EasyToken/scripts/master/telegramwallet/build.sh
bash build.sh /directory
</pre>
***