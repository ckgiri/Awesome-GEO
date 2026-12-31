# Templates you can copy

Fill in the parts in square brackets and delete what you do not need. Only write what is true. [Back to the list](../README.md)

## 1. A page that answers one question

```
Title: [The question in your buyer's words]

[The answer in one or two sentences, with the number in it.]

What changes the answer
- [Size, country, season or version]: [how the number changes]

[A table, if people compare options]

How we know
[Your test, your invoices, or a link to the source]

Who this is not for
[One honest limit]

Written by [name], [why they know]. Facts checked on [date].
```

See a finished example in [How to write a page AI can quote](writing-pages.md#a-full-example).

## 2. An About page AI can read

```
[Company] is a [type of business] in [city, country], started in [year].
We [what you do] for [who].
Prices start at [price] and most customers pay [range].
We serve [places]. We do not serve [places].
We have [number] [customers, repairs, users] as of [month and year].
Contact: [phone], [email], [address]
```

## 3. Twenty questions to track

Fill the gaps with your own product, place and price.

- Best [product] for [type of person]
- Best [product] under [price]
- [Product] that works with [other product]
- [Product] for [problem], what should I buy?
- Is [type of product] worth it for a small [business or home]?
- [Rival] alternatives for [need]
- [Rival A] or [Rival B] for [need]?
- Cheapest way to [job] in [place]
- Who does [service] near [place] on [day]?
- How much does [service] cost in [place]?
- What can go wrong with [service]?
- What should I ask before I hire a [trade]?
- How do I choose a [product]?
- Which [product] lasts longest?
- Which [product] is easiest for a beginner?
- [Product] for [strict need, such as an allergy or a rule]
- Is [your brand] any good?
- [Your brand] or [rival]?
- What are the problems with [your brand]?
- How much does [your brand] cost?

The last four name your brand. Report them on their own, because they always score higher.

## 4. Tracking sheet

Download the [tracking sheet](../data/tracking-sheet.csv) and open it in Excel or Google Sheets. It has two example rows. Delete them before you begin. [How to use it](measuring.md#a-free-tracking-sheet)

## 5. See AI visits in Google Analytics

Google Analytics now has a ready-made [AI Assistant channel](https://support.google.com/analytics/answer/9756891). It covers ChatGPT, Gemini, DeepSeek, Copilot, Grok and others. It does not include AI Overviews and AI Mode.

To see each tool on its own, make a [custom channel group](https://support.google.com/analytics/answer/13051316) with one channel per tool. Set "Source" to "matches regex", and use one line for each channel:

```
.*(chatgpt|openai).*
.*gemini.*
.*copilot.*
.*perplexity.*
.*claude.*
```

Put these channels above "Referral", because Google Analytics uses the first rule that fits.

## 6. Company details for your home page

This is structured data. It helps search engines get your facts right. On its own it [will probably not get you cited](https://ahrefs.com/blog/schema-ai-citations/). Test it with the [schema validator](https://validator.schema.org/).

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[Company]",
  "url": "https://[yourdomain.com]/",
  "logo": "https://[yourdomain.com]/logo.png",
  "description": "[One plain sentence about what you do]",
  "email": "[email]",
  "telephone": "[phone]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[street]",
    "addressLocality": "[city]",
    "postalCode": "[postcode]",
    "addressCountry": "[two letter country code]"
  },
  "sameAs": [
    "https://www.linkedin.com/company/[name]",
    "https://www.youtube.com/@[name]"
  ]
}
</script>
```

Google has its own guides for [companies](https://developers.google.com/search/docs/appearance/structured-data/organization), [products](https://developers.google.com/search/docs/appearance/structured-data/product), [articles](https://developers.google.com/search/docs/appearance/structured-data/article) and [local businesses](https://developers.google.com/search/docs/appearance/structured-data/local-business).

## 7. Ask a site to fix a wrong fact

```
Subject: Wrong price on your page about [topic]

Hello [name],

Your page [link] says our [product] costs [wrong price].
The price is [right price] since [date]. You can check it here: [link].

Could you update that line? AI tools quote your page, so readers now see the old price.

Thank you,
[Name], [role] at [company]
```

## 8. Ask to be added to a comparison

```
Subject: A [product] your list of [topic] does not have

Hello [name],

I read your list [link]. It does not include [your product], which I work on.

It fits people who [need]. It costs [price]. It is a poor choice if [honest limit].
You can test it free here: [link]. I can send a login if that helps.

If it does not suit your list, no problem at all.

[Name], [role] at [company]
```

Say that you work there. Never offer money or gifts for a mention.

## 9. A one-page monthly report

```
AI search report, [month and year]

Questions tracked: [number]   Tools: [names]   Tries per question: [number]

Named in:      ChatGPT [X of Y]   Google AI [X of Y]   [other] [X of Y]
Linked in:     ChatGPT [X of Y]   Google AI [X of Y]   [other] [X of Y]
Visits from AI tools: [number], [percent] of all visits
Sales or sign-ups from those visits: [number]

Sites AI linked most for our questions: 1. [site]  2. [site]  3. [site]
What we changed: [one line]
What we do next: [one line]
What we are not sure about: [one line]
```
