## Quick Instructions

Download the latest release (windows, mac or linux) and extract the files - https://github.com/cedricscheepers/binanceduster/releases

Check the wiki for explanation of all the properties available for the bot. The link is https://github.com/cedricscheepers/binanceduster/wiki/config

Once everything is up and running enter [read this](#getting-binance-duster-running) to get it running.

### Important Note

Binance Duster does not promote, recommend or support purchasing 'settings' to run your bot. There are no magic settings and blindly using someone else's settings puts your money at risk.

## Detailed Instructions

1. [Download Binance Duster to your computer](#download-binance-duster-to-your-computer)
2. [Create a Binance account and get your API keys](#create-a-binance-account-and-get-your-api-keys)
3. [Buy your Binance Duster license](#buy-your-binance-duster-license)
4. [Update the Binance Duster config file](#update-the-binance-duster-config-file)
5. [Getting Binance Duster running](#getting-binance-duster-running)

### Download Binance Duster to your computer

1. Go to this link: https://github.com/cedricscheepers/binanceduster/releases.
2. Download the latest release of Source code.zip
3. Unzip the file and put it in a folder where you want to keep it. Anywhere is fine, but it is recommended to keep the path to the folder fairly short (i.e. keep the path name short - we have had issues with some extremely long and deep folder paths).
4. We have 3 versions for Mac, Windows and Linux. Delete the 2 files you do not need.

### Create a Binance account and get your API keys

If you are already using another bot that interacts with Binance, then simply use those APIs.  Alternatively, create an account at [Binance](https://www.binance.com) (we currently only support Binance). Remember to use BNB to pay your transaction fees.

1. Create and verify your account and set up 2FA protection.
2. Go to settings / API keys.
3. Create an API key with all options enabled, except “withdraw”. The API key will have a SECRET key. IMPORTANT: make a copy of your secret key as this will be hidden permanently. You will use this key in your config.json file to enable the bot to connect to your exchange account.
4. Go to account. Ensure the setting "Using BNB to pay for fees（50% discount)" is selected.

![Using BNB to pay for fees](https://support.binance.com/hc/article_attachments/115001743492/1.jpg)

Note: It is taking a long time to get accounts. Start early!

### Buy your Binance Duster license

1. Go here: Buy License
1. Go through the online checkout process.
    1. A Note on Transaction Fees: Remember to add your tranasction fee to the purchase if you are coming from CoinBase or another site where fees are extracted from the transfer amount, rather than added to it.
    1. Most wallets will calculate fees for you. If you cannot determine the fee, use a page like this to estimate the fee: https://coinb.in/#fees.
1. At check out you will be asked to enter your “default” API key. Enter the first API key you created at Bittrex/Poloniex/Binance. (Not your secret key – never give these away). The other API key pair will be used in step 4 below.
1. After you complete your purchase you will wait for a few minutes or a couple of hours. BTC takes a long time sometimes for the purchase to reach confirmations. Then you will get an email from Binance Duster with your Binance Duster License key. Record this License key somewhere. It will be used in step 4 below.
1. Watch for email from the “@binanceduster” domain (no-reply@ binanceduster.com).

### Update the Binance Duster config file

1. When you receive an email containing your license key, then you can update your config.json file.
1. Go to the folder where your Binance Duster files are stored.
1. Open up the config.json file in a text editor. For Windows users just use notepad++ (NOT notepad - it will insert incorrect characters in your file), for Mac users the Brackets or TextEdit applications are recommended. (You will need to download Brackets – it is free). Linux users, well, you know what to do - any appropriate text editor.
1. Update these settings (read about these settings here [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json)):

```
{  
  "app": {  
    "licenceKey": "Your Binance Duster license key in received via email",  
  },  
  "binance": {  
    "key": "Your Binance API key",  
    "secret": "Your Binance API secret",  
    "market": "BTC"   // or "ETH"  
  },  
}  
```

5. By default, Binance Duster will manage your BNB. If you do not want the bot to manage your BNB and potentially sell your BNB, then set this:

```
{
  "bnb": {
    "manageBalance": false
  }
}
```

6. Click save

Now you are ready to go with the default bot dusting settings.

### Getting Binance Duster running

1. MacOS: Simply double-click the file duster-macos, or
    1. Open Terminal
    1. Go to the directory where you copied Binance Duster too
    1. Type ./duster-macos
1. Windows: Simply double click the duster-win.exe file that you will find in your Binance Duster folder. (NOTE: If this does not work, trying using the Command Prompt to type the cmd file name manually, as described here [here](https://www.wikihow.com/Run-a-Program-on-Command-Prompt).) You will need to leave this window OPEN until you are ready to stop the bot.
1. Give it a couple of seconds to start running. You will see it load up on the terminal.