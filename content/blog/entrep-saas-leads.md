---
title: "How about getting leads for your SaaS?"
date: 2026-01-23T09:20:21+01:00
draft: false
tags: ["BiP","APIFY x Firecrawl","Sales Pipeline","Scrapping x OutBound","Selfishness as virtue?"]
description: 'Finding people that actually need your services. A story post the first ten.'
url: 'how-to-get-customers-programmatically'
---

**Tl;DR**

I let go most of my ,first ten' clients saying: *from next year you put the price for the custom cool app you said you needed and deserved so much*.

Guess what happened as I didnt put the effort to find the right avatar.

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/entrepreneur/#offers/" title="Offers | Docs ↗" icon="book-open" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/entrepreneur/marketing/" title="Marketing | Docs ↗" icon="book-open" >}}
{{< /cards >}}

+++ About [Selfishness and business](#about-been-selfish)


**Intro**

Yes, I need to find new customers :)

We come from the [sales pipeline *v1 post*](https://jalcocert.github.io/JAlcocerT/apify/), also with APIFY.

Because sometimes when you listen to [what it works for others](#how-has-this-happened) your mind explodes.

And when you are prepared to listen, sometime you also ready to [record the session](https://youtu.be/qQ13MKLfqYQ).

Knowing how to get clients is a must skill if you are building: *if you got more vibe coded webaps and repos in github than actual client, stay*

{{< cards >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/entrepreneur/bip/" title="BiP | Docs ↗" icon="book-open" >}}
  {{< card link="https://jalcocert.github.io/JAlcocerT/docs/entrepreneur/bip/#initial-prompts-for-success" title="Vibe Coding | Docs ↗" icon="book-open" >}}
{{< /cards >}}

But also if you want to build sth that can help others: *ive met people doing $$$ ,just' by selling leads*

And...I know, you can post on social media how great ❄️ you are - Same as everybody does.

Including those that are 'all about frontend' and are LITERALLY one paycheck away from living under the bridge.

Or...expecting to be rescued from your taxes.

Like the ones you will be generating after getting leads right for your SaaS by following this post.

> Dont blame them, they deserve such lifestyle

> > PS: in their eyes, you dont :)

## How has this happened?

As always, a series of tinkering steps.

This started at [this post](https://jalcocert.github.io/JAlcocerT/software-for-marketing-agencies/), with [this 123 session](https://youtu.be/qQ13MKLfqYQ)

{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/Scrap_Tools" title="Scrap Tools ↗" icon="github" >}}
  {{< card link="https://github.com/JAlcocerT/leads-slubnechwile" title="Leads SlubneChwile x APIFY ↗" icon="github" >}}
{{< /cards >}}

I Got to know that Cool marketing agencies are using: `https://apify.com/`. 

> Apify is the largest ecosystem where developers build, deploy, and **publish web scrapers**, AI agents, and automation tools.

{{% steps %}}


### Tested n8n automations

And APIFY has a good integration for n8n.

![n8n compatibility with apify](/blog_img/selfh/automation/n8n-apify.png)

Check that out if you have an [automation agency](https://jalcocert.github.io/JAlcocerT/pro-agency-automation/#n8n-x-apify).

### Sales Pipeline 101

Where I was testing [APIFY fantastic API](https://jalcocert.github.io/JAlcocerT/apify/).

It was all thank to [a 123 meeting](https://jalcocert.github.io/JAlcocerT/software-for-marketing-agencies/#apify-can-do-that) with marketers


{{% /steps %}}

## Building around APIFY

This is not going to be with n8n.

This is going to be built to last, without been fragile.

And is not going to be as custom tool for anyone: *just for me*.

So no business problem to be defined.

This is aimed to solve the attraction and conversion bottlenecks for me.

Lets get to it:

* https://apify.com
  * https://docs.apify.com/platform

> Your full‑stack platform for web scraping

<!-- 
https://github.com/JAlcocerT/leads-slubnechwile/blob/main/apify-101.ipynb 
-->

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAlcocerT/leads-slubnechwile/blob/main/apify-101.ipynb)

Once you have extracted, like from `compass/crawler-google-places`

```sh
#git clone https://github.com/JAlcocerT/leads-slubnechwile
!python apify/scrape_photographers.py
```

### Lead Enrichment x FireCrawl

Some people uses `hunter.io` to get an email.

But what if you know scrapping?

{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/Scrap_Tools" title="Scrap Tools ↗" icon="github" >}}
{{< /cards >}}

It happens that you can do your own enrichment to the pulled data: *because with this one, you just have raw contact data*

```sh
/home/jalcocert/Desktop/leads-slubnechwile/venv/bin/python apify/json_to_csv.py && ls -lh leads.csv && head -n 5 leads.csv
#title;price;phone;categories;website
```

Now, lets plug some cool stuff: *understand better potential prospects, to see if they qualify to your product/service*


```sh
!python3 
```

Also, to combine firecrawl with BAML and OpenAI for the **ultimate lead enchrichment flow**.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAlcocerT/leads-slubnechwile/blob/main/101-firecrawl.ipynb)


I could not resist to try also with **these scrapping frameworks**

* ScrapeGraph

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAlcocerT/leads-slubnechwile/blob/main/101-scrapegraph.ipynb)


* Crawl4AI

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAlcocerT/leads-slubnechwile/blob/main/101-crawl4ai.ipynb)

--- 

## Conclusions

This is all from the start doing goal for this year: *Go all-in to find new clients*

Pros say they its all about: disqualifying, more than qualify everyone is what makes you earn money.

DOnt follow your passion.

Dont find a public for a given product.

Do reverse: detect a public (avatar, a profile) that can be segmented in an easy way and find out what they want to buy.

> We wont low friction, but SOME friction

This will potentially fill my *DWY pipeline*.

The one created [here](https://jalcocert.github.io/JAlcocerT/selling-with-a-landing-website/#conclusions).

One year *aka 12 months* is what you need to change your business (and life).

Ive seen it happen: *Programming, marketing and sales is all you need*

```sh
whois genkinfy.com | grep -i -E "(creation|created|registered)"
```

Want this implemented for your business?

Depending on your technical skill and what you need the data for:

| Alternative | Best For... | Type |
| --- | --- | --- |
| **Bright Data** | High-volume enterprise scraping and best-in-class proxy networks. | Infrastructure / No-code |
| **Apollo.io** | Directly finding B2B contacts without building your own scraper. | Lead Database |
| **PhantomBuster** | Social media automation (LinkedIn, Twitter, etc.) with a "set it and forget it" workflow. | No-code Automation |
| **Octoparse** | Visual, point-and-click scraping for people who don't want to code. | No-code Tool |
| **Clay** | Integrating scraped data with AI to write personalized outreach emails. | Data Enrichment |
| **ScrapingBee** | Developers who want a simple API to handle proxies and headless browsers. | Developer API |

Or prefer to keep your Ego safe (vs) take this bet and see if people/B2B **actually want** your services?

{{< cards >}}
  {{< card link="https://consulting.jalcocertech.com" title="Consulting Services" image="/blog_img/entrepre/tiersofservice/dwi/selfh-landing-astro-fastapi-bot.png" subtitle="Consulting - Tier of Service" >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/web/1ton-webook.png" subtitle="Distilled knowledge via web/ooks to enable you to create" >}}
{{< /cards >}}

[Choose your ~~business~~ game](https://youtu.be/qsXxckCbci0?si=hH5rgUp3bwjTKHSy).

Focus. Win.

```mermaid
graph LR
    %% Unit Economics Engine
    subgraph Engine [Unit Economics Engine]
        P[Price] --> M1{x}
        Q[Quantity/Volume] --> M1
        M1 -- "Revenue" --> GM[Gross Margin %]
        GM -- "Gross Profit" --> OM[Operating Margin %]
        OM -- "Operating Income" --> IB[Interest/Borrowing Cost]
        IB -- "EBT" --> TB[Tax Burden %]
        TB -- "Net Profit" --> A
    end

    %% Main Flow
    A[Business Net Profit<br/>Focus] -- "5x Life Expenses" --> B{Allocation Hub}

    %% Distribution Branches
    B -- "x2.5 (50%)" --> C["Keep & Grow Wealth<br/>(Diversify)"]
    B -- "x1.5 (30%)" --> D[Tax]
    B -- "x1.0 (20%)" --> E[Lifestyle]

    %% Styling
    style Engine fill:#f0f4f8,stroke:#0056b3,stroke-width:2px
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style C fill:#d4edda,stroke:#28a745,stroke-width:2px
    style D fill:#f8d7da,stroke:#dc3545,stroke-width:1px
    style E fill:#fff3cd,stroke:#ffc107,stroke-width:1px
```

### What are my plans around client adquisition

I will use this mainly for a couple projects:

1. [The weddings](https://jalcocert.github.io/JAlcocerT/bring-eyes-to-your-saas/) B2B flow (B2C goes the ad route)
2. The [custom real estate](https://jalcocert.github.io/JAlcocerT/custom-re-rag) web/app as a *high ticker* with [custom demo emailed to potential clients](https://github.com/JAlcocerT/moi-realestate-pro-astro-bot/blob/master/z-sales-automation.md) 
3. The Gen-AIBI [on demand data analytics](https://github.com/JAlcocerT/langchain-db-ui/blob/master/Z_PGSQL-GenBI/sales.md) thats coming
4. People need clients, so an UI wrapper around this will be valuable on its own :)

Stay tuned. 

```mermaid
graph 
    %% Unit Economics Engine
    subgraph Engine [Unit Economics Engine]
        P[Price] --> M1{x}
        Q[Quantity/Volume] --> M1
        M1 -- "Revenue" --> GM[Gross Margin %]
        GM -- "Gross Profit" --> OM[Operating Margin %]
        OM -- "Operating Income" --> IB[Interest/Borrowing Cost]
        IB -- "EBT" --> TB[Tax Burden %]
        TB -- "Net Profit" --> Goal
    end

    %% Styling
    style Engine fill:#f0f4f8,stroke:#0056b3,stroke-width:2px
    style Goal fill:#f9f,stroke:#333,stroke-width:2px
```

The year has just started.

```mermaid
graph LR
    A[Apify: Initial Discovery] -->|Scrapes| B(Directory/Social Platform)
    B --> C{Data Storage}
    C -->|Store Raw| D[(SQLite / CSV)]
    D --> E[Firecrawl: Deep Enrichment]
    E -->|Analyze Website| F[AI Processing / LLM]
    F -->|Personalization Lines| G[(Final Lead Database)]
    G --> H{Outreach Action}
    H --> I[Cold Email: Instantly/Smartlead]
    H --> J[LinkedIn: Social Automation]
    H --> K[CRM: HubSpot/Pipedrive]
    I --> L[Response Handling]
    J --> L
    L --> M[Closed Deal]
```

And I got a way to mirror what a high-growth sales teams do.

```mermaid
graph LR
    A[(Lead Database)] --> B{Lead Scoring}
    B -->|High Score| C[Sales Team / SDRs]
    B -->|Low Score| D[Marketing / Nurture]
    
    C --> C1[Cold Calling]
    C --> C2[1:1 LinkedIn]
    C --> C3[Personalized Email]
    
    D --> D1[Newsletter / Content]
    D --> D2[Retargeting Ads]
    
    C1 & C2 & C3 --> E{Interest?}
    E -->|Yes| F[CRM: Sales Opportunity]
    E -->|No| D
```

### About been Selfish

Some thoughts around: "A trader is a man who earns what he gets and does not give or take the undeserved."

Many people assume Rand’s "selfishness" means being unkind. 

However, she argued that if you truly self-respect, you will naturally value other independent, productive people.

You might help a friend in need—not because it’s a "duty" to sacrifice yourself, but because that friend is a "value" to you and seeing them happy increases your own happiness.

Before moving forward: *the free -100%ROI for my time investment to learn what I do and how?*

{{< cards >}}
  {{< card link="https://ebooks.jalcocertech.com" title="DIY via ebooks" image="/blog_img/shipping/dna-1ton-ebook.png" subtitle="Distilled knowledge via web/ooks to enable you to create" >}}
{{< /cards >}}

#### 1. The Randian Business Model: The "Productive Achievement"

In business, Rand’s "non-sacrificial" concept manifests as **Rational Capitalism**.

* **Self-Supporting (Profitability):** A business must be profitable to exist. Rand would argue that a company relying on government subsidies or "bailouts" is not a "self-supporting" entity—it is a "moocher." True self-respect in business comes from creating a product that people *want* to buy.
* **Neither Sacrifices Others to Himself (Integrity):** This means no fraud, no lying to shareholders, and no "cronyism." You don’t get ahead by sabotaging competitors or lobbying for laws that hurt them. You get ahead by being **better**.
* **Nor Sacrifices Himself to Others (Value-Based Employment):** This applies to the boss and the employee.
* **The Boss:** Shouldn't feel guilty for being rich or "owe" a job to someone who isn't productive.
* **The Employee:** Doesn't "sacrifice" their life for the company. They trade their time and talent for a paycheck and experience. If the trade isn't fair, a Randian walks away.

**The Business Motto:** *"I don't work for you, and you don't work for me. We work with each other for our own separate benefits."*

---

#### 2. Could a Stoic be a "Trader"?

**Yes, absolutely.** In fact, a Stoic might be the most effective trader you ever meet, but for different reasons than a Randian.

While Rand values the **result** (the profit, the building), the Stoic values the **process** (doing the job correctly and ethically).

How the Stoic "Trader" Operates:

* **The Goal is "Internal":** A Randian trader is devastated if their business fails because they see it as a failure of their creative power. A Stoic trader thinks: *"I did my best to negotiate fairly and work hard. The market crashed—that was outside my control. I am still a man of character, so I am still successful."*
* **The "Preferred Indifferent":** Stoics like Epictetus taught that wealth is a "Preferred Indifferent." It is better to have it than not, but it doesn't change your worth. Therefore, a Stoic can trade aggressively and earn millions, but they won't be "possessed" by their possessions.
* **Justice as a Core Virtue:** Stoics believe in "Justice" (the duty to act fairly toward the human community). A Stoic trader wouldn't cheat a customer not because it's "irrational" (Rand's view), but because it violates the "social bond" of humanity.

| Action | Randian Executive | Stoic Executive |
| --- | --- | --- |
| **Hiring** | Hires the "best" to maximize profit. | Hires the "best" to fulfill their duty well. |
| **Losing a Client** | Frustration; loss of a "earned value." | Calm; the client was "not under my control." |
| **Competition** | A battle of competence to prove who is superior. | An opportunity to practice excellence (Arete). |

Which approach sounds more sustainable for a long-term career? 

The high-octane drive of Rand, or the "unshakable" calm of the Stoic?

---

## FAQ

### More Scrapping Ideas

{{< cards >}}
  {{< card link="https://github.com/JAlcocerT/Scrap_Tools" title="Scrap Tools ↗" icon="github" >}}
{{< /cards >}}

* https://github.com/browser-use/browser-use

>  🌐 Make websites accessible for AI agents. Automate tasks online with ease. 

See also:

1. LangChain Web Scrapping

2. Browserless

* https://github.com/browserless/browserless

>  Deploy headless browsers in Docker. Run on our cloud or bring your own. Free for non-commercial uses. 

summary: 'Crawl4AI is an open-source web crawler and scrapper tailored for LLMs and AI applications.

It offers asynchronous crawling, data extraction, and various features for enhanced performance and scalability.'

* https://github.com/saifyxpro/HeadlessX

> MIT |  A lightweight, self-hosted headless browser automation platform. Designed as an alternative to Browserless, built for speed, privacy, and scalability. 

---

## Related Posts

Learn from related SaaS building and business posts:

- [How are you selling? Webify (v0.1) Edition](https://jalcocert.github.io/JAlcocerT/using-stripe-with-flask/)
- [We/Books so that you DIY](https://jalcocert.github.io/JAlcocerT/interesting-books-and-diy-offer/)
- [CRM and No Code Tools for Business](https://jalcocert.github.io/JAlcocerT/no-code-tools-for-business/)
- [Firebase Auth SDK. Social Login and email verification.](https://jalcocert.github.io/JAlcocerT/firebase-auth-101/)
