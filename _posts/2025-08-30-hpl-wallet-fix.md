---
title: Recovering assets on Hyperliquid that were transferred on incompatible networks such as `base` and `arbitrum`
layout: default
---

* This will become a table of contents (this text will be scrapped).
{:toc}

# Recovering assets on Hyperliquid that were transferred on incompatible networks such as `base` and `arbitrum`

## Issue

Transferring assets from a wallet to Hyperliquid requires the same underlying network. For example, a user has some USDC on the Coinbase wallet and it is stored on the `base` network. Hyperliquid accepts the `arbitrum` network for transferring USDC as shown in the image below. The Hyperliquid website warns that the address can only receive USDC on `arbitrum`.

When sending an amount of USDC on `base` to USDC on `arbitrum` erroneously, then this amount is subtracted from `base`, but not added to `arbitrum` (on Hyperliquid). It is not possible to undo this transaction, and the money could be considered lost. This leads to the question: Is there an alternative to recovering the funds?

<div style="display: flex; justify-content: center; align-items: center; gap: 10px;">
    <!-- <img src="/assets/images/2025-08-30-hpl-wallet-fix/im1.jpg" alt="Description" style="max-width: 200px; height: auto;"> -->
    {% include image.html src="/assets/images/2025-08-30-hpl-wallet-fix/im1.jpg" alt="Description" style="max-width: 200px; height: auto;" %}
</div>

## Solution

The recovery is possible, because the deposit address is tied to the wallet from Hyperliquid. The private key for that wallet can be exported and used on other EVM-compatible chains like Base, as addresses are identical across them. For that, we need to export the Hyperliquid wallet, and then import it in the Coinbase `base` wallet or any other wallet such as from MetaMask.

### Exporting Hyperliquid wallet

First, we have to export the Hyperliquid wallet. For this, go to the settings, and click on `Export Email Wallet`. After that, copy the private key and seed phrase.

<div style="display: flex; justify-content: center; align-items: center; gap: 10px;">
    {% include image.html src="/assets/images/2025-08-30-hpl-wallet-fix/im2.jpg" alt="Hyperliquid Export 1" style="max-width: 200px; height: auto;" %}
    {% include image.html src="/assets/images/2025-08-30-hpl-wallet-fix/im3.jpg" alt="Hyperliquid Export 2" style="max-width: 200px; height: auto;" %}
</div>

### Importing Hyperliquid wallet to Coinbase wallet

You can import the Hyperliquid wallet to Coinbase wallet, MetaMask or others. For Coinbase we need the seed phrase that we saved (not the private key). Then we proceed with the following steps: Open the app, open the address management, click on `Import a wallet`, then on `Recovery phrase` and enter the recovered phrase manually. It should be a 12 word sentence such as this `apple banana cherry dog eagle fish grape house igloo jump kite lemon`.

<div style="display: flex; justify-content: center; align-items: center; gap: 10px; padding: 10px;">
    {% include image.html src="/assets/images/2025-08-30-hpl-wallet-fix/im4.png" alt="Hyperliquid Import" style="max-height: 300px; height: auto;" %}
</div>

After that, the "lost" funds should appear in the Coinbase wallet. You can swap the USDC funds directly from `base` to `arbitrum` if you want them to appear on Hyperliquid.
