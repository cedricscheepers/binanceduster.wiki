```
{
  "app": {
    "name": "Binance Duster",
    "licenseKey": "",
    "refreshRate": 1
  },
  "binance": {
    "key": "Your Binance API key",
    "secret": "Your Binance API secret",
    "market": "BTC"
  },
  "bnb": {
    "manageBalance": true,
    "buyWhenLessThan": 0.2,
    "preferredBalance": 3,
    "sellWhenMoreThan": 4
  },
  "notifications": {
    "change": true,
    "critical": true,
    "information": true,
    "orders": true,
    "warnings": true
  },
  "telegram": {
      "token": "123456789:ABcdEFghIJklMNopQRstUVwxYZ123456789",
      "chatID": 123456789
  }
}
```

## name

```
{
  "app": {
    "name": "Binance Duster"
  }
}
```

Give your bot a custom name. By default set to "Binance Duster".

## licenseKey

```
{
  "app": {
    "licenseKey": ""
  }
}
```

Insert the license key that you received from Binance Duster here. Note that a license key is only valid on 1 computer, registered to 1 email address.

## refreshRate

```
{
  "app": {
    "refreshRate": 1
  },
}
```

Sets how often your Binance Duster should check for dust, in minutes. Use integer numbers only. 

## key

```
{
  "binance": {
    "key": "Your Binance API key"
  }
}
```

Your Binance API key.

## secret

```
{
  "binance": {
    "secret": "Your Binance API secret"
  }
}
```

Your Binance API secret.

## market

```
{
  "binance": {
    "market": "BTC"
  }
}
```

Define the market you are trading in. Options are BTC or ETH.

## manageBalance

```
{
  "bnb": {
    "manageBalance": true
  }
}
```

Either true or false. Defines if you would like Binance Duster to also manage your BNB balance. If set to true, then the remaining settings are not referenced.

## buyWhenLessThan

```
{
  "bnb": {
    "buyWhenLessThan": 0.2
  }
}
```

Only used if manageBalance is true. Binance Duster will buy BNB (up to the preferredBalance) when it is below this setting.

## preferredBalance

```
{
  "bnb": {
    "preferredBalance": 3
  }
}
```

Only used if manageBalance is true. Binance Duster will buy BNB up to this setting when it is either below buyWhenLessThan or more than sellWhenMoreThan.

## sellWhenMoreThan

```
{
  "bnb": {
    "sellWhenMoreThan": 4
  }
}
```

Only used if manageBalance is true. Binance Duster will sell BNB (up to the preferredBalance) when it is above this setting.

## change

```
{
  "notifications": {
    "change": true
  }
}
```

Binance Duster will output all change notifications to both the terminal and Telegram (if Telegram is set up). Change notifications include a change in your BNB balance.

## critical

```
{
  "notifications": {
    "critical": true
  }
}
```

Binance Duster will output all critical notifications to both the terminal and Telegram (if Telegram is set up). Critical notifications include warning to ...

## information

```
{
  "notifications": {
    "information": true
  }
}
```

Binance Duster will output all informative notifications to both the terminal and Telegram (if Telegram is set up). Information notifications include ...


## orders

```
{
  "notifications": {
    "orders": true
  }
}
```

Binance Duster will output all order notifications to both the terminal and Telegram (if Telegram is set up). Order notifications tell you how many buy / sell transactions will be possible given your current BNB balance. These are just estimates.

## warnings

```
{
  "notifications": {
    "warnings": true
  }
}
```

Binance Duster will output all warning notifications to both the terminal and Telegram (if Telegram is set up). Warning notifications include warnings to inform you that your BNB balance is low and you need to manually increase it.

## token

```
{
  "telegram": {
      "token": "123456789:ABcdEFghIJklMNopQRstUVwxYZ123456789"
  }
}
```

Insert your Telegram token here to receive notifications. See [Telegram setup](https://github.com/cedricscheepers/binanceduster/wiki/Telegram-setup)

## chatID

```
{
  "telegram": {
      "chatID": 123456789
  }
}
```

Insert your Telegram chatID here to receive notifications. See [Telegram setup](https://github.com/cedricscheepers/binanceduster/wiki/Telegram-setup)