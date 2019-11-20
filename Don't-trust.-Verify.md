The following guide is going to explain how to verify your KMD rewards claim transaction.

First, open the online tool [https://pbca26.github.io/hw-kmd-reward-claim/#enable-verify](https://pbca26.github.io/hw-kmd-reward-claim/#enable-verify).

Choose your vendor, then click on "Check Rewards" button.

Below UTXO data you should see two buttons "Show Xpub" and "Claim Rewards". Click on "Show Xpub" to reveal your Xpub key. Copy it to clipboard.

**Warning:** never post your Xpub anywhere on the Internet as it's going to leak all public addresses associated with a given Xpub key (account).

![Xpub](https://imgur.com/1HWUlLJ.png)

Download and open the latest BIP39 web tool [https://github.com/iancoleman/bip39/releases](https://github.com/iancoleman/bip39/releases). Open it in a new browser tab, navigate to BIP32 section, pick KMD coin and enter your Xpub in "BIP32 Root key" field. 

![BIP39 tool root key](https://imgur.com/uEJO72z.png)

Scroll down to Derived addresses list. You should find one or all of your UTXO associated public addresses in that list.

![BIP39 tool derived addresses list](https://imgur.com/d8kFSCA.png)

Go back to KMD claiming tool tab, click on "Claim Rewards" button. Toggle "Don't broadcast transaction" switch on . This will prevent broadcasting your transaction and only display raw transaction after it's signed by hardware wallet. You might need to switch between tabs if you're using Trezor.

![Claim rewards part 1](https://imgur.com/djtLBnJ.png)

Follow all instructions, verify and confirm all requests that you see on the screen and/or hw device.

![Raw transaction hex](https://imgur.com/K2UyENZ.png)

If all is good you should see a similar long string on your screen. Copy it to clipboard.

Open [https://www.atomicexplorer.com/#/transaction-decoder](https://www.atomicexplorer.com/#/transaction-decoder). Paste previously copied raw transaction string and press "Decode transaction" button. Scroll down and verify in "outputs" section that the address and amount are matching to what you saw on "Claim Rewards" modal.

![Atomic Explorer](https://imgur.com/RiH6jSX.png)

If all values check out you can try to broadcast your transaction via [https://www.kmdexplorer.io/tx/send](https://www.kmdexplorer.io/tx/send)

![Komodo Explorer broadcast](https://imgur.com/VZpxeOd.png)

Alternatively you can use KMD rewards claiming tool again with "Don't broadcast transaction" switch set off.

In case **ANY** of the values don't match please stop using KMD claiming tool immediately and submit a Github ticket [https://github.com/pbca26/hw-kmd-reward-claim/issues/new](https://github.com/pbca26/hw-kmd-reward-claim/issues/new) or tag pbca26#5430 on Komodo discord server.