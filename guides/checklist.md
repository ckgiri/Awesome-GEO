# GEO checklist

40 checks, sorted by how much they matter. If you only have an hour, do part 1. [Back to the list](../README.md)

## 1. Can AI tools reach you? (do this first)

If this part fails, nothing else on the page helps.

- [ ] Your robots.txt does not block `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot` or `Bingbot`. [How to check](ai-bots.md)
- [ ] Your firewall or CDN does not block them either. Look for "bot fight" or "block AI bots" switches.
- [ ] Your main text shows with JavaScript turned off.
- [ ] Your key pages are in Google. Search for `site:yourdomain.com`.
- [ ] Your key pages are in Bing. Copilot uses the Bing index.
- [ ] No key page carries `noindex` or `nosnippet` by accident.
- [ ] Your sitemap lists your key pages, and nothing that is dead.
- [ ] Each key page can be reached by links from your home page. AI bots visit fewer pages than Google does.
- [ ] Your site is included in AI features in Search Console, under Settings, then Search generative AI.

## 2. Does the page answer the question?

- [ ] The page answers one clear question, or a small group of close ones.
- [ ] The title uses the words a buyer would use.
- [ ] The exact answer is in the text: the price, the size, the time, the number.
- [ ] No vague word stands where a fact should be. Look for "affordable", "fast", "leading" and "best in class".
- [ ] The limits are there too: who it is not for, what it does not do.
- [ ] Key facts are text. They are not only inside an image, a video or a PDF.
- [ ] Important answers are not hidden behind a tab or a "read more" button.
- [ ] Headings say what the section contains.
- [ ] A table is used where people compare things.
- [ ] The page has something that no other page has: your test, your data, your photos.

## 3. Can people trust it?

- [ ] A real person or team is named as the author.
- [ ] The page shows when it was last changed, and the date is true.
- [ ] Claims link to the original source.
- [ ] Your About page says who you are, where you are and what you sell, in plain words.
- [ ] Your contact details are easy to find.
- [ ] Old pages with wrong facts are fixed or removed.

## 4. Does the rest of the web agree?

- [ ] Your name is written the same way everywhere.
- [ ] Prices, hours and addresses match on your site, your profiles and your listings.
- [ ] Your Google Business Profile and Bing Places entries are complete, if you serve a local area.
- [ ] You have claimed your business in the [ChatGPT Business Hub](https://chatgpt.com/business-hub/).
- [ ] You know which sites AI tools link to for your 20 questions.
- [ ] You are on those sites, or you have an honest plan to be.
- [ ] Real customers are asked for real reviews.

## 5. Are you measuring?

- [ ] Google Search Console is set up, and you have opened the generative AI report.
- [ ] Bing Webmaster Tools is set up, and you have opened the AI Performance report.
- [ ] Your analytics groups visits from AI tools together.
- [ ] You have a list of 20 or more real buyer questions.
- [ ] You ask each question several times, in each AI tool.
- [ ] You write down the date, the tool, the country and the sources shown.
- [ ] You look at sales or sign ups from AI visits, and not only at mentions.
- [ ] You repeat all this each month.

## Skip these for now

- An llms.txt file, unless you publish developer docs
- Special AI markup
- Rewriting every page in question and answer form
- Making pages longer
- Paying for a tracking tool before the free reports are set up
