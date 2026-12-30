---
title: Privacy Policy
description: Last updated December 30, 2026
permalink: /privacy/
---
<style>.legal{max-width:720px;margin:0 auto;text-align:left}.legal h2{text-align:left;font-size:1.4em;margin-top:1.6em}.legal ul{padding-left:1.4em}.legal li{font-size:1rem;line-height:1.6;margin:.4em 0}</style>
<div class="legal" markdown="1">

AlgoVue is a free app made by {{ site.owner }} ("I"). This page says what the app and this website collect, where it goes, and why. AlgoVue has no ads and sells no data.

## What stays on your device

- Your strategies, backtest results and settings.
- Downloaded price data.
- Any API keys you enter and your Alpaca sign-in, kept in the device's secure storage.
- Error reports. They leave the device only if you copy one and send it to me.
- Daily holdings notifications, which the app works out on the device.

## What leaves your device

- **Strategy backup.** The app signs in to Google Firebase with an anonymous ID (no name, email or account) and keeps a copy of your strategies there, so only that install can read them.
- **Price data from Yahoo Finance.** Unless you use Alpaca, the app asks Yahoo Finance directly for the prices your strategies need. Yahoo sees which tickers are asked for and your internet address. The app sends no name, account or ID, and not your strategies.
- **Price data from Alpaca.** If you choose Alpaca in Settings, or already used your own Alpaca account in the app, it asks Alpaca Securities for prices instead, using your Alpaca sign-in or your own key. Alpaca then sees which tickers are asked for and your internet address. If you sign in with Alpaca, Alpaca's own page handles your login. The last step passes through AlgoVue's server on Google Firebase, which does not keep it. AlgoVue receives only a token that lets it read price data, never your password, and the token is kept on your device. AlgoVue asks only for price data on a paper (practice) account and never places trades.
- **Ask AI.** When you use Ask AI, what you type and the strategy you are working on are sent to write an answer: to OpenRouter and the model you picked if you signed in with OpenRouter, to OpenAI if you use your own OpenAI key, or, for the free requests that come with the app, to OpenAI through AlgoVue's server. Signing in with OpenRouter gives AlgoVue a key to your OpenRouter account, kept on your device. Some free models' providers may keep or learn from what you send; OpenRouter lists each one's policy.
- **Free AI requests.** AlgoVue's server runs on Google Firebase. It passes on what you send and does not store it. To keep the free requests within their limits, it counts them under your install's anonymous ID, and per day under a scrambled form of your internet address. Google also logs the time and internet address of each request for about 30 days.
- **Usage statistics.** The app tells Google Analytics which screens and features you use and whether they worked: for example that a backtest ran, which built-in sample you opened, that you asked the AI for a change, or that an error of some kind happened. It comes with a random ID made on your device, your system, the app version and your rough location, which Google works out from your internet address. It never includes your own strategies or their names, the tickers in them, what you type, or your keys. You can turn it off in Settings, under Privacy.
- **This website** uses Google Analytics to count visits.

Each of these services handles data under its own privacy policy: [Google](https://policies.google.com/privacy), [Yahoo](https://legal.yahoo.com/us/en/yahoo/privacy/index.html), [Alpaca](https://alpaca.markets/disclosures), [OpenAI](https://openai.com/policies/privacy-policy), and [OpenRouter](https://openrouter.ai/privacy).

## Your choices

- Choose Yahoo Finance or Alpaca for prices in Settings, under Market data.
- Sign out of Alpaca or OpenRouter in Settings to delete that sign-in from your device. You can also delete the AlgoVue key in your OpenRouter account.
- You can also disconnect AlgoVue under Alpaca Connect in your Alpaca dashboard.
- Uninstalling the app deletes what it stored on the device.
- To have your backed-up strategies deleted, {% include contact-line.html %}.

## Children

AlgoVue is not meant for anyone under 18.

## Changes

If this policy changes, this page will show the new date at the top.

## Contact

Questions about privacy: {% include contact-line.html %}.

</div>
