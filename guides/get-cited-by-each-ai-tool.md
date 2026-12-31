# How to get cited by ChatGPT, Google AI, Gemini, Copilot, Perplexity, Claude and Grok

Each AI tool finds pages in its own way. This page says what each company has published, and what you can do about it. [Back to the list](../README.md)

## At a glance

| AI tool | Where it finds pages | Bot to allow | Free report for site owners |
|---|---|---|---|
| **ChatGPT** | Its own search, and [partners that include Microsoft](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) | `OAI-SearchBot` | None that we found |
| **Google AI Overviews and AI Mode** | The normal Google index | `Googlebot` | [Search Console](https://search.google.com/search-console/about) |
| **Gemini app** | [Google Search](https://aistudio.google.com/docs/google-search) | `Googlebot`, with `Google-Extended` allowed | None that we found |
| **Microsoft Copilot** | [Bing](https://learn.microsoft.com/en-us/microsoft-365/copilot/manage-public-web-access) | `Bingbot` | [Bing Webmaster Tools](https://www.bing.com/webmasters/about) |
| **Perplexity** | Its own search bot | `PerplexityBot` | None that we found |
| **Claude** | Web search, helped by its own search bot | `Claude-SearchBot` and `Claude-User` | None that we found |
| **Grok** | [Web search](https://docs.x.ai/docs/guides/tools/search-tools) and posts on X | Not named in the xAI pages we read | None that we found |
| **Meta AI** | Meta's own search bot, among others | `Meta-WebIndexer` | None that we found |

Start with Google and Bing. They have free reports, and Copilot depends on Bing.

## ChatGPT

ChatGPT sent [95.66% of all AI visits](https://seranking.com/blog/ai-traffic-research-study/) in one large study, so most sites should put it first.

OpenAI [names three things](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization) that decide which pages appear: how well the page matches, how recent it is, and how well it helps with what the person wants to do.

- **Allow `OAI-SearchBot`.** Sites that block it [are not shown](https://developers.openai.com/api/docs/bots) in ChatGPT search answers.
- **Get into Bing.** ChatGPT works with other search companies, and OpenAI's help page links to Microsoft's privacy policy as one of them.
- **Match the job.** For "how do I renew my passport", OpenAI says a step-by-step guide may rank higher. For "where do I apply", the form itself may come first.
- **Cover the smaller questions.** Pages found in [more of ChatGPT's hidden searches](https://arxiv.org/abs/2610.15382) were cited more.
- **Claim your business** in the [ChatGPT Business Hub](https://chatgpt.com/business-hub/), and send a [product feed](https://chatgpt.com/merchants/) if you run a shop.

## Google AI Overviews and AI Mode

Google says there is [no special markup and no special file](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) for its AI features. They use the normal index.

- **Do normal SEO first.** A page must be in Google's index to be used.
- **Answer the follow-up questions too.** Google sends several related searches at once. For "how to fix a lawn full of weeds" it may also search "how to prevent weeds in lawn".
- **Write in question form where it fits.** An AI Overview appeared on [64.7% of searches written as questions](https://arxiv.org/abs/2605.14021), and on 13.7% of all searches in the same study.
- **Check the Search Console setting.** Your site must not be switched off under [Search generative AI](https://support.google.com/webmasters/answer/16908024).
- **Keep shop and local data complete** in Merchant Center and Business Profile.

## Gemini app

- **Do the Google steps above.** Gemini can check its answers against Google Search.
- **Know what `Google-Extended` does.** If you block it, your pages are not used for Gemini training or for its live answers. Google Search is not affected.
- **Expect fewer links.** Google says [not all Gemini answers show sources](https://support.google.com/gemini/answer/14143489), so count mentions as well.

## Microsoft Copilot

Copilot writes its own search, sends it to Bing, and answers from the results.

- **Set up Bing Webmaster Tools** and send your sitemap. You can copy your settings from Google Search Console.
- **Open the [AI Performance report](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).** It shows the searches Copilot wrote before it cited you. Use those words on your pages.
- **Use [IndexNow](https://www.indexnow.org/)** so Bing hears about a changed page at once.
- **Read [Microsoft's writing advice](https://about.ads.microsoft.com/en/blog/post/october-2025/optimizing-your-content-for-inclusion-in-ai-search-answers).** It is the most practical of all the company guides.

## Perplexity

- **Allow `PerplexityBot`** in robots.txt and in your firewall. Perplexity [recommends both](https://docs.perplexity.ai/docs/resources/perplexity-crawlers).
- **Be patient.** Its bot needed [more than 90 days](https://arxiv.org/abs/2612.02670) to come back to half of a typical site's pages.
- **Look at the sources it shows.** It lists them beside each answer, so you can see which sites to be on.

You will read lists of "Perplexity ranking factors" online. We found no Perplexity page that confirms them.

## Claude

- **Allow `Claude-SearchBot` and `Claude-User`.** Anthropic says that blocking either one [may lower how often you are seen](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler).
- **Do not block by IP address.** Anthropic says this can stop it from reading your robots.txt.
- **Do not trust your visit count.** In one small test, [all 20 clicks from Claude](https://aiseolabnotes.com/notes/chatgpt-clicks-are-tagged-claude-clicks-are-not/) arrived with no sign of where they came from.

## Grok

- **Keep your page readable without JavaScript.** Grok opens web pages while it answers.
- **Post your news on X.** Grok can search posts there.
- **Do not count on robots.txt.** In a [2026 test](https://arxiv.org/abs/2611.30546), the xAI search tool did not follow it.

## Meta AI

- **Allow `Meta-WebIndexer`.** Meta says this [helps it cite and link to you](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers).

## One plan for all of them

1. Let the bots in. The [ready robots.txt files](ai-bots.md#three-ready-robotstxt-files) cover all the names above.
2. Get your key pages into both Google and Bing.
3. Put the [exact answer](writing-pages.md) on the page.
4. Get [mentioned on sites](where-to-get-mentioned.md) that AI tools read.
5. [Measure each tool on its own](measuring.md). They rarely agree.
