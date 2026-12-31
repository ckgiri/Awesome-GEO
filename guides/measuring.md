# How to measure GEO

You can do this for free. The hard part is reading the numbers in an honest way. [Back to the list](../README.md)

## Four things to count

| What | Question it answers | Where to look |
|---|---|---|
| **Mentions** | Does the AI say our name? | Ask it, or use a tracking tool |
| **Citations** | Does it link to our pages? | Bing Webmaster Tools, Search Console, or ask it |
| **Visits** | Do people click through? | Your web analytics |
| **Results** | Do those people buy or sign up? | Your web analytics or sales system |

Report all four. Mentions alone look good on a slide and pay no bills.

## Start with the free reports

**Google Search Console** has a generative AI report with impressions, clicks and click rate for AI Overviews, AI Mode and Discover. The Insights report groups the topics you appear for, and shows your impression share. Google was still [rolling out the topic groups](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) in December 2026, so you may not see them yet.

**Bing Webmaster Tools** has an [AI Performance report](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview). It shows which pages are cited in Copilot and Bing, and the searches the AI wrote to find them. Those searches are the most useful free GEO data there is, because they show you the AI's own words.

## Find AI visits in your analytics

Google Analytics now has an [AI Assistant channel](https://support.google.com/analytics/answer/9756891) that does this for you. Open your traffic report and look for it. It covers ChatGPT, Gemini, DeepSeek, Copilot, Grok and others.

To see each tool on its own, or if you use another analytics tool, make a group for visits from these addresses. The [templates page](templates.md#5-see-ai-visits-in-google-analytics) has the rules to copy:

`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`, `claude.ai`, `meta.ai`

ChatGPT adds `utm_source=chatgpt.com` to its links. Two warnings:

- The count is too low. In [one small test](https://arxiv.org/abs/2612.28568), visits from Claude's web app carried no sign of where they came from.
- The tag proves little by itself. People copy and share links with the tag still on them.

AI Overview clicks look like normal Google visits in your analytics. Use Search Console for those.

## A free tracking sheet

Download the [ready-made sheet](../data/tracking-sheet.csv), or make one with these columns. Use one row for each time you ask:

| Date | Tool | Country | Question | Brands named, in order | Were we named? | Were we linked? | Pages linked |
|---|---|---|---|---|---|---|---|

Then follow these rules:

1. **Use 20 or more real buyer questions.** Leave your brand name out of most of them.
2. **Ask in a new chat,** signed out or with memory turned off. Your history changes the answer.
3. **Ask each question several times.** The first brand named changes [32% of the time](https://arxiv.org/abs/2611.30819). Seven or eight tries can find a clear leader. Close races need more than 25.
4. **Keep each AI tool apart.** Engines [rarely share the same sources](https://arxiv.org/abs/2609.22655).
5. **Stay in one country,** or record each country on its own. [Place changes the sources](https://arxiv.org/abs/2610.24081).
6. **Never change the question list in the middle.** If you must, start a new count.

No time for all that? Ask ten questions five times each, in ChatGPT and in Google AI Mode, once a month. That is 100 answers. It gives you a rough picture, so treat small changes as noise.

## How big must a change be?

A [December 2026 experiment](https://arxiv.org/abs/2612.20318) gives a useful guide. Its authors work for a tracking tool company.

- With 20 questions, a brand named in 20% to 40% of answers must move about **18 points** before the change is real.
- If you also changed the question list, it must move about **31 points**.
- Adding more questions helps more than repeating the same ones.

So a report that says "up 4 points this week" says nothing.

## Did our work cause the change?

AI tools are growing by themselves. One site saw ChatGPT visits grow [5.7 times](https://arxiv.org/abs/2606.04362), but pages it had not touched grew 3.5 times as well. To be fair to yourself:

1. Pick ten similar pages.
2. Change five and leave five alone.
3. Compare the two groups after two or three months.

To test one page before you publish it, [OpenGEO](https://github.com/dcefferty/OpenGEO) runs the old and the new version against your rivals.

## A monthly report that fits on one page

- Mentions: named in X of Y answers, for each AI tool
- Citations: from Bing and Google, compared with last month
- Visits and sales from AI tools, and their share of the total
- The three sites AI linked most for our questions
- What we changed, and what we will change next
- One line on what we are not sure about

The advertising industry group IAB has a [free framework](https://www.iab.com/guidelines/measuring-visibility-in-the-ai-era/) if you need shared words for a bigger team.
