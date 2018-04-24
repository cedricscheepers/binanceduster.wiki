The questions we get most often are:

* [What is the definition for dust](#what-is-the-definition-for-dust)
* [How does Binance Duster work](#how-does-binance-duster-work)
* [Can I run my bot on 2 computers](#can-i-run-my-bot-on-2-computers)
* [Where do I get support](#where-do-i-get-support)
* [Do I have to stop the bot when changing settings](#do-i-have-to-stop-the-bot-when-changing-settings)
* [Can I use USDT as the market currency](#can-i-use-usdt-as-the-market-currency)
* [Can I use a VPS](#can-i-use-a-vps)
* [BNB balance x](#bnb-balance-x)
* [x estimated orders possible](#x-estimated-orders-possible)
* [x of y tokens with dust can be dusted](#x-of-y-tokens-with-dust-can-be-dusted)
* [x tokens dust optimized](#x-tokens-dust-optimized)
* [Manually dust XXX](#manually-dust-xxx)

## What is the definition for dust

Dust is a token / coin on an exchange (such as Binance) with a balance of less than 1 (using whichever market, BTC, ETH, USDT, etc). Binance Duster therefore considers all tokens / coins that has a balance of less than 1 (< 1) as containing dust.

## How does Binance Duster work

Binance Duster works on a very simple basis. It finds coins that contains dust. Dust is defined as a coin that has a balance of less than 1. Once Binance Duster found dust, it will do the following in order to remove / optimise the dust:

1. By default, Binance does not allow to transactions where the minimum is less than 1 (for most coins). If this is not the case, Binance Duster will immediately sell the coin using the BNB market.  
1. Otherwise, Binance Duster attempts to buy 1 more coin using BNB as the market.  
1. If this purchase was successful, Binance Duster will sell the new balance of the coin.  If not, it will ask you to manually remove the dust of the particular coin.  

## Can I run my bot on 2 computers

No. Your Binance Duster license is only valid for 1 computer.

## Where do I get support

Please submit a ticket to https://support.binanceduster.com, or email us at support@binanceduster.com.

## Do I have to stop the bot when changing settings

Yes. We are working on a feature detect changes and automatically restart, but we do not yet have a release date for this change.

## Can I use USDT as the market currency

No. As very few pairs are available on Binance's USDT market, it is just not viable at this stage to use USDT as the market. We will continue to monitor the USDT market on Binance and add functionality if it makes sense.

## Can I use a VPS

Yes. Run your Binance Bot from the same VPS as your other bots. Binance Duster uses few resources, it will not interfere with any of the other bots.

## BNB balance x

This is your current BNB balance, using the market as you defined in your config.json file.

## x estimated orders possible

This is the estimated number of additional buys and sells you can do before your BNB is finished. It is a very rough indication, as it only takes into account the historical orders you've made since the bot was running. It does not reference your trade history on Binance.

## x of y tokens with dust can be dusted

Of all the tokens with a balance, y of them (the second number) contains dust. Of those, x (the first number) can be dusted with Binance Duster using our technique. This number is increasing over time as Binance supports more and more coins on the BNB market.

## x tokens dust optimized

Of all the tokens you have that contains dust, this would be the number of them that has dust that cannot be further optimized. These were either already too little to do anything else with, or that has been optimized by Binance Duster.

## Manually dust XXX

Let us use CND as an example. At times it is too expensive to dust a coin using Binance Duster. But we still want you to dust it, as it will increase your trading capital. To do this:

1. Log into [Binance](https://www.binance.com).
2. Go to the Basic Exchange.

![Select the Basic Exchange](http://www.binance-register.com/wp-content/uploads/2017/12/2.png)

3. Click on the BNB market

![Click on the BNB market](https://coinpixie.com/wp-content/uploads/2018/01/binance-bnb-dust.jpg)

4. Type CND (in this example) and select CND/BNB
5. Select the Market sell order tab
6. Select 100%
7. Sell