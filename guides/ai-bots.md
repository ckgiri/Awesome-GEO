# AI bots and robots.txt

Which bots to let in, which you can refuse, and files you can copy. [Back to the list](../README.md)

<p align="center"><img src="../assets/ai-bots.svg" alt="Search bots, visitor bots and training bots, and which to allow" width="100%"></p>

## What happens if you block each one

| Bot | Company | Job | If you block it |
|---|---|---|---|
| `OAI-SearchBot` | [OpenAI](https://developers.openai.com/api/docs/bots) | Search | You are not shown in ChatGPT search answers |
| `ChatGPT-User` | OpenAI | Opens pages for a user | robots.txt may not apply, says OpenAI |
| `GPTBot` | OpenAI | Training | Your content should not be used for training |
| `Claude-SearchBot` | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Search | You may be harder to find in Claude |
| `Claude-User` | Anthropic | Opens pages for a user | Claude cannot open your page for a question |
| `ClaudeBot` | Anthropic | Training | Future content is left out of training |
| `PerplexityBot` | [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) | Search | You may not appear in Perplexity |
| `Perplexity-User` | Perplexity | Opens pages for a user | It generally ignores robots.txt, says Perplexity |
| `Googlebot` | [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) | Search, AI Overviews, AI Mode | You leave Google Search too. Do not do this to stop AI |
| `Google-Extended` | Google | Setting for Gemini training and grounding | No effect on Google Search |
| `Bingbot` | [Microsoft](https://www.bing.com/webmasters/help/which-crawlers-does-bing-use-8c184ec0) | Search, Copilot | You leave Bing and Copilot |
| `Applebot-Extended` | [Apple](https://support.apple.com/en-us/119829) | Setting for training | You stay in Siri and Spotlight |
| `Meta-WebIndexer` | [Meta](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) | Search | Meta AI may not cite you |
| `Amzn-SearchBot` | [Amazon](https://developer.amazon.com/amazonbot) | Search | You may not appear in Alexa answers |
| `MistralAI-Index` | [Mistral](https://docs.mistral.ai/robots) | Search | You may not appear in Mistral's assistant |
| `DuckAssistBot` | [DuckDuckGo](https://duckduckgo.com/duckduckgo-help-pages/results/duckassistbot) | Sources for AI answers | Your normal DuckDuckGo ranking stays the same |
| `CCBot` | [Common Crawl](https://commoncrawl.org/ccbot) | Open web archive | You leave an archive that many AI models are trained on |

## Three ready robots.txt files

Your robots.txt lives at `yourdomain.com/robots.txt`. If you have one already, add these lines to it and keep your own rules.

**1. Open to everything.** Best for most businesses that want to be found.

```
User-agent: *
Allow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

**2. Yes to AI search, no to AI training.** Best for publishers, artists and writers who still want readers.

```
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: Meta-ExternalAgent
User-agent: MistralAI-Training
User-agent: CCBot
Disallow: /

User-agent: *
Allow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

Two notes. Meta uses `Meta-ExternalAgent` for more than training, so read [its page](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) first. `Google-Extended` also covers how Gemini apps use your pages for live answers.

**3. No to AI search and AI training.** You stay in normal search.

```
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: GPTBot
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: ClaudeBot
User-agent: PerplexityBot
User-agent: Perplexity-User
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: Meta-ExternalAgent
User-agent: Meta-ExternalFetcher
User-agent: Meta-WebIndexer
User-agent: Amazonbot
User-agent: Amzn-SearchBot
User-agent: Amzn-User
User-agent: MistralAI-Index
User-agent: MistralAI-User
User-agent: MistralAI-Training
User-agent: DuckAssistBot
User-agent: CCBot
Disallow: /

User-agent: *
Allow: /
```

This file does not take you out of Google AI Overviews and AI Mode. For that, use the [Search Console setting](https://support.google.com/webmasters/answer/16908024).

## robots.txt is a polite request

Good bots follow it. Not all bots are good, and not all AI tools follow it for live visits. A [November 2026 study](https://arxiv.org/abs/2611.30546) found that the OpenAI and xAI search tools it tested did not. If you must keep a page private, put it behind a login.

Blocking late does little. A [120 day test](https://arxiv.org/abs/2612.05667) found that pages already stored were still used after the site said no.

## Check your firewall

This is the problem people miss most. Your robots.txt says yes, and your firewall says no.

- Look for settings called "Block AI bots", "Bot Fight Mode" or "Super Bot Fight Mode".
- Perplexity says that Cloudflare's Bot Fight Mode [can still stop its bots](https://docs.perplexity.ai/docs/resources/perplexity-crawlers), even with a rule that allows them.
- Look at your server logs for the bot names above. Many 403 or 429 answers mean they are being turned away.

## Is that bot real?

Anyone can use the name "GPTBot". To be sure, compare the visitor's IP address with the company's own list:

- OpenAI: [search](https://openai.com/searchbot.json), [visitor](https://openai.com/chatgpt-user.json), [training](https://openai.com/gptbot.json)
- Perplexity: [search](https://www.perplexity.ai/perplexitybot.json), [visitor](https://www.perplexity.ai/perplexity-user.json)
- Google: [how to verify](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests)
- DuckDuckGo: [list](https://duckduckgo.com/duckassistbot.json)
