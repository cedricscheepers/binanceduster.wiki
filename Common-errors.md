The best way to use this page is to use the Search feature at the top to search for keywords in your error.

The most common error messages are:

* [App name should be set](#app-name-should-be-set)
* [License Key should be set](#license-key-should-be-set)  
* [Invalid license key](#invalid-license-key)
* [Expired license key](#expired-license-key)
* [Refresh rate should be an integer bigger than 0](#refresh-rate-should-be-an-integer-bigger-than-0)  
* [Binance Key should be set](#binance-key-should-be-set)  
* [Binance Secret should be set](#binance-secret-should-be-set)  
* [Binance Market should be set](#binance-market-should-be-set)  
* [BNB buyWhenLessThan should be smaller than preferredBalance](#bnb-buywhenlessthan-should-be-smaller-than-preferredbalance)  
* [BNB buyWhenLessThan should be larger than 0](#bnb-buywhenlessthan-should-be-larger-than-0)
* [BNB preferredBalance should be smaller than sellWhenMoreThan](#bnb-preferredbalance-should-be-smaller-than-sellwhenmorethan)  
* [Manually dust XXX](#manually-dust-xxx)  

## App name should be set

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > name is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as in the following code example:

```
{
  "app": {
    "name": "My Binance Duster"
  }
}
```

## License Key should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > licenseKey is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as per the email you received from Binance Duster, as in the following code example:

```
{
  "app": {
    "licenseKey": "Binance Duster license key"
  }
}
```

## Invalid license key

Once you have purchased Binance Duster, you will receive a license key from Binance Duster via an email address from the domain @binanceduster.com. This license key should be entered in the corresponding [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) field as follow:

```
{
  "app": {
    "licenseKey": "abcdef123456xyz"
  }
}
```

If you are using the same license key on multiple computers, it may cause an error, as the license key is only valid for 1 computer / server. Please contact us should you wish to set it up on multiple computers.

## Expired license key

License keys are expired if we suspect you are distributing it to other users. If your license key is expired, contact our support team to handle the case and we will get you back up and running as quickly as possible.

## Refresh rate should be an integer bigger than 0  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > refreshRate is not allowed to be empty.  It has to contain a number, with no decimals, equal to or greater than 1, with no "" to enclose it, as in the following code example:

```
{
  "app": {
    "refreshRate": 1
  }
}
```

## Binance Key should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting binance > key is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as in the following code example:

```
{
  "binance": {
    "key": "Your Binance API key"
  }
}
```

## Binance Secret should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting binance > secret is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as in the following code example:

```
{
  "binance": {
    "secret": "Your Binance API secret"
  }
}
```

## Binance Market should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting binance > market is not allowed to be empty.  It has to contain a 3 character string (either BTC or ETH), using "" to enclose the string, as in the following code example:

```
{
  "binance": {
    "market": "BTC"
  }
}
```

## BNB buyWhenLessThan should be smaller than preferredBalance  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, if and only if BNB > manageBalance is set to TRUE, the setting BNB > buyWhenLessThan is not allowed to be empty.  It has to contain a number, with or without decimals, which is less than the setting BNB > preferredBalance, with no "" to enclose it, as in the following code example:

```
{
  "bnb": {
    "manageBalance": true,
    "buyWhenLessThan": 0.2,
    "preferredBalance": 3
  }
}
```

## BNB buyWhenLessThan should be larger than 0

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, if and only if BNB > manageBalance is set to TRUE, the setting BNB > buyWhenLessThan is not allowed to be equal too or less than 0.  It has to contain a number, with or without decimals, which is less than 0, with no "" to enclose it, as in the following code example:

```
{
  "bnb": {
    "buyWhenLessThan": 0.2
  }
}
```

## BNB preferredBalance should be smaller than sellWhenMoreThan 

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, if and only if BNB > manageBalance is set to TRUE, the setting BNB > preferredBalance is not allowed to be empty.  It has to contain a number, with or without decimals, which is less than the setting BNB > sellWhenMoreThan, with no "" to enclose it, as in the following code example:

```
{
  "bnb": {
    "manageBalance": true,
    "preferredBalance": 3,
    "sellWhenMoreThan": 4
  }
}
```

## Manually dust XXX

A strategy Binance Duster uses to get rid of dust is to buy more of the coin, and then to sell it. [Binance](https://www.binance.com) does not allow transaction less than a coin to proceed, therefore, this strategy is required.

This notification will occur when the particular coin is too expensive, and you currently do not have enough BNB to buy a whole coin. The best will be to log into [Binance](https://www.binance.com), go to the BNB market, search for this coin, and sell 100%.

An alternative is to increase your BNB [preferredBalance](https://github.com/cedricscheepers/binanceduster/wiki/config.json), but this is counter productive as you have less capital to trade with.