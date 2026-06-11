# FinancePrompt Lab

A little tool I built for myself because I kept rewriting the same prompts over and over when I was using AI to help with finance and trading stuff. It's a single HTML page with a bunch of ready-made prompt templates for finance pros (analysts, compliance, PMs) and for traders (options, technical analysis, crypto, etc).

## What it does

- Switch between **Professional** and **Trader** modes at the top
- Pick a domain tab (Valuation, Options Strategy, Risk Management, etc)
- Click a template card to open it in the side panel
- Fill in the `[VARIABLE]` fields and watch the prompt update live
- Hit "Copy filled prompt" and paste it straight into your AI tool of choice
- There's also a little sidebar that explains what prompting techniques each template uses and why they help
- There's a market strip up top with live SPY/QQQ/IWM and BTC/ETH prices that refreshes every minute (hit refresh to update on demand)
- If a template has a `[TICKER]` field, filling it in pulls a live quote underneath the field

## Running it

There's nothing to install. Just open `index.html` in a browser.

## Deploying

It's a static file so it works fine on Vercel. Easiest way: drag the project folder into a new Vercel project (or run `vercel` from the folder with the Vercel CLI), no build command or output directory needed since `index.html` sits at the root.

## Why I made this

I'm interested in the overlap between finance and AI, and most of the prompting advice out there is generic. I wanted something built specifically around the kinds of analysis finance people and traders actually do — DCFs, options greeks, earnings calls, portfolio stress tests, that kind of thing — with the prompting techniques (chain of thought, role prompting, structured output) baked in so you don't have to think about it every time.

## License

Do whatever you want with it.

— Kenny
