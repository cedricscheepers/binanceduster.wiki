# Common errors

The best way to use this page is to use the Search feature at the top to search for keywords in your error.

The most common error messages are:

* App name should be set  
* License Key should be set  
* Refresh rate should be an integer bigger than 0  
* Binance Key should be set  
* Binance Secret should be set  
* Binance Market should be set  
* Binance buyWhenLessThan should be smaller than preferredBalance  
* Binance preferredBalance should be smaller than sellWhenMoreThan  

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

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > licenseKey is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as per the email you received from Binance Duster, as in the following code example:

```
{
  "binance": {
    "key": "Your Binance API key"
  }
}
```

## Binance Secret should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > licenseKey is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as per the email you received from Binance Duster, as in the following code example:

```
{
  "binance": {
    "secret": "Your Binance API secret",
  }
}
```

## Binance Market should be set  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting app > licenseKey is not allowed to be empty.  It has to contain a string, using "" to enclose the string, as per the email you received from Binance Duster, as in the following code example:

```
{
  "binance": {
    "market": "BTC"
  }
}
```

Possible values here are:
* BTC
* ETH

## Binance buyWhenLessThan should be smaller than preferredBalance  

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting BNB > refreshRate is not allowed to be empty.  It has to contain a number, with no decimals, equal to or greater than 1, with no "" to enclose it, as in the following code example:

```
{
  "bnb": {
    "manageBalance": true,
    "buyWhenLessThan": 0.2,
    "preferredBalance": 3
  }
}
```

## Binance preferredBalance should be smaller than sellWhenMoreThan 

In the [config.json](https://github.com/cedricscheepers/binanceduster/wiki/config.json) file, the setting BNB > preferredBalance is not allowed to be empty.  It has to contain a number, with no decimals, equal to or greater than 1, with no "" to enclose it, as in the following code example:

```
{
  "bnb": {
    "manageBalance": true,
    "preferredBalance": 3,
    "sellWhenMoreThan": 4
  }
}
```