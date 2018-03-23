# config.json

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

abc

## secret

```
{
  "binance": {
    "secret": "Your Binance API secret"
  }
}
```

abc

## market

```
{
  "binance": {
    "market": "BTC"
  }
}
```

abc

## manageBalance

```
{
  "bnb": {
    "manageBalance": true
  }
}
```

abc

## buyWhenLessThan

```
{
  "bnb": {
    "buyWhenLessThan": 0.2
  }
}
```

abc

## preferredBalance

```
{
  "bnb": {
    "preferredBalance": 3
  }
}
```

abc

## sellWhenMoreThan

```
{
  "bnb": {
    "sellWhenMoreThan": 4
  }
}
```

abc

## change

```
{
  "notifications": {
    "change": true
  }
}
```

abc

## critical

```
{
  "notifications": {
    "critical": true
  }
}
```

abc

## information

```
{
  "notifications": {
    "information": true
  }
}
```

abc

## orders

```
{
  "notifications": {
    "orders": true
  }
}
```

abc

## warnings

```
{
  "notifications": {
    "warnings": true
  }
}
```

abc

## token

```
{
  "telegram": {
      "token": "123456789:ABcdEFghIJklMNopQRstUVwxYZ123456789"
  }
}
```

abc

## chatID

```
{
  "telegram": {
      "chatID": 123456789
  }
}
```

abc