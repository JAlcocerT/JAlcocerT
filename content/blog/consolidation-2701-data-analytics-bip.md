---
title: "Data Analytics, Built in Public: From SQL to Generative BI (2020–2026)"
date: 2027-01-22T09:00:00+01:00
draft: false
tags: ["Consolidation 2027","Building in Public","Data Analytics","Business Intelligence","GenBI","Power BI","SQL"]
description: 'Six years of data analytics posts in one map: SQL, Power BI and ML basics, self-hosted BI tools, telemetry and geo data, and LLMs that answer questions from your database.'
url: 'data-analytics-built-in-public'
---

**TL;DR**

This blog started in 2020 with a post on getting started with SQL. Six years
later the data posts end with an LLM that writes SQL against PostgreSQL and
picks the chart. This is the map in between: the fundamentals, the soft
skills, the tools, the projects, and one real delivery for a hospital team.

*Part 4 of the January 2027 consolidation series. Previous: [DIY IoT projects,
built in public](https://jalcocert.github.io/JAlcocerT/diy-iot-projects-built-in-public/).*

---

## Intro

Data analytics grew up alongside this blog, as both the day job and the side
projects. So these posts come in two flavours: what the job taught me (people, requirements, meetings),
and what I built on the side to see if the tools live up to the hype.

---

## The Timeline

| When | Post | What I built or learned |
|------|------|-------------------------|
| Jul 2020 | [Getting started with SQL](https://jalcocert.github.io/JAlcocerT/sql-data-analytics/) | One of the first posts on this blog |
| Oct–Nov 2020 | [Decision making](https://jalcocert.github.io/JAlcocerT/decision-making-data-analytics/), [ML for analysts](https://jalcocert.github.io/JAlcocerT/machine-learning-data-analytics/), [ROC curves](https://jalcocert.github.io/JAlcocerT/machine-learning-the-roc-curve-in-detail/), [A/B testing](https://jalcocert.github.io/JAlcocerT/AB-Testing-for-data-analytics/) | The analytical basics |
| Dec 2020 | [Power BI 101](https://jalcocert.github.io/JAlcocerT/about-powerbi/) | DAX and M, query folding, R/Python visuals |
| 2021 | [Storytelling](https://jalcocert.github.io/JAlcocerT/story-telling-data-analytics/), [branding](https://jalcocert.github.io/JAlcocerT/selling-ideas-in-data-analytics/), [time management](https://jalcocert.github.io/JAlcocerT/time-management-data-analytics/), [meetings](https://jalcocert.github.io/JAlcocerT/effective-meetings-data-analytics/) | The skills that decide whether analysis gets used |
| 2022 | [Product vision](https://jalcocert.github.io/JAlcocerT/product-skills-for-data-analytics/), [PySpark](https://jalcocert.github.io/JAlcocerT/guide-python-PySpark/) | Data products, and big data in Python |
| 2023 | [Negotiation](https://jalcocert.github.io/JAlcocerT/negotiation-skills-data-analytics/), [the 80/20 rule](https://jalcocert.github.io/JAlcocerT/pareto-principle-for-data-analytics/), [querying S3 with boto](https://jalcocert.github.io/JAlcocerT/aws-s3-python-boto-queries/) | Requirements are negotiated; insights are a vital few |
| Jan 2025 | [Geospatial data and a GoPro](https://jalcocert.github.io/JAlcocerT/geospatial-data/) | GPS from video metadata after karting |
| Feb 2025 | [Bayes](https://jalcocert.github.io/JAlcocerT/bayes-theorem-with-python/), [BI tools in Docker](https://jalcocert.github.io/JAlcocerT/setup-bi-tools-docker/), [databases in Docker](https://jalcocert.github.io/JAlcocerT/setup-databases-docker/) | Superset, Metabase and Redash, self-hosted |
| Apr 2025 | [BRD vs FRD](https://jalcocert.github.io/JAlcocerT/brd-vs-frd-for-data-analytics/), [D&A architecture](https://jalcocert.github.io/JAlcocerT/data-analytics-architecture/) | Requirements for the LLM era; the medallion architecture |
| May 2025 | [AI/BI with PyGWalker](https://jalcocert.github.io/JAlcocerT/ai-bi-tools/) | Streamlit PoC dashboards without waiting for data engineering |
| Sep 2025 | [Jira's data model with AI](https://jalcocert.github.io/JAlcocerT/jira-data-model-with-ai/) | Analysing requirements, PDF to Markdown |
| Nov–Dec 2025 | [Interviews](https://jalcocert.github.io/JAlcocerT/excel-data-analytics-interviews/), [calculus](https://jalcocert.github.io/JAlcocerT/calculus-101/), [algebra](https://jalcocert.github.io/JAlcocerT/algebra-101/) | Kimball vs lakehouse, and the maths again |
| Jan 2026 | [A hospital's CI/CD](https://jalcocert.github.io/JAlcocerT/improving-healthcare-analytics/) | A success story: GitHub Actions and containers |
| Jan 2026 | [Plug-and-play analytics](https://jalcocert.github.io/JAlcocerT/plug-and-play-data-analytics/), [Gen-BI](https://jalcocert.github.io/JAlcocerT/creating-a-generative-bi-solution/) | LLMs answering from PostgreSQL, then choosing the chart |
| Feb 2026 | [Power BI and Fabric agents](https://jalcocert.github.io/JAlcocerT/about-powerbi-and-fabric/), [maps](https://jalcocert.github.io/JAlcocerT/geo-maps-and-data/) | Agents in workspaces; geo analytics and videos as code |
| Mar 2026 | [F1 data animations](https://jalcocert.github.io/JAlcocerT/f1-data-animated/) | Telemetry stories with fastf1 |
| Jul 2026 | [Maps v2](https://jalcocert.github.io/JAlcocerT/geo-data-analytics/), [self-hosted D&A](https://jalcocert.github.io/JAlcocerT/selfhosting-data-analytics/) | Sun and terrain for home buyers; the open-source toolbox |

---

## How Do You Get Started in Data Analytics?

The same way this blog did: [SQL](https://jalcocert.github.io/JAlcocerT/sql-data-analytics/),
then enough statistics to not fool yourself ([A/B
testing](https://jalcocert.github.io/JAlcocerT/AB-Testing-for-data-analytics/),
[ROC curves](https://jalcocert.github.io/JAlcocerT/machine-learning-the-roc-curve-in-detail/),
[Bayes](https://jalcocert.github.io/JAlcocerT/bayes-theorem-with-python/)),
then one BI tool well. For me that was [Power
BI](https://jalcocert.github.io/JAlcocerT/about-powerbi/), and the posts
collect the DAX and M formulas I kept looking up.

Then come the parts nobody teaches: [the 80/20
rule](https://jalcocert.github.io/JAlcocerT/pareto-principle-for-data-analytics/)
for finding the vital few insights, and [interview
prep](https://jalcocert.github.io/JAlcocerT/excel-data-analytics-interviews/)
that asks about Kimball vs lakehouse modelling, not just syntax.

---

## Why Do Good Analyses Go Unused?

Because the soft skills decide it. Between 2021 and 2023 I wrote about the
ones that mattered most in the job:
[storytelling](https://jalcocert.github.io/JAlcocerT/story-telling-data-analytics/),
[product vision](https://jalcocert.github.io/JAlcocerT/product-skills-for-data-analytics/)
(the power of asking the right questions),
[negotiation](https://jalcocert.github.io/JAlcocerT/negotiation-skills-data-analytics/)
(a process of discovery that makes sure requirements are met), and
[meetings](https://jalcocert.github.io/JAlcocerT/effective-meetings-data-analytics/)
that actually sync people up.

In 2025 the requirements side came back: a [BRD and an
FRD](https://jalcocert.github.io/JAlcocerT/brd-vs-frd-for-data-analytics/)
make a project deliverable, and they turn out to be the best prompt structure
for AI coding tools too.

---

## Which BI Tools Can You Self-Host?

Plenty. [BI tools in
Docker](https://jalcocert.github.io/JAlcocerT/setup-bi-tools-docker/) sets up
Superset, Metabase and Redash. [Databases in
Docker](https://jalcocert.github.io/JAlcocerT/setup-databases-docker/) covers
the other end. [Self-hosted
D&A](https://jalcocert.github.io/JAlcocerT/selfhosting-data-analytics/)
checks which database clients are really open source (DBeaver Community,
HeidiSQL, Beekeeper Community) and which aren't.

For quick proofs of concept, [PyGWalker in
Streamlit](https://jalcocert.github.io/JAlcocerT/ai-bi-tools/) lets a business
analyst ship a dashboard without waiting for a pipeline. The
[architecture post](https://jalcocert.github.io/JAlcocerT/data-analytics-architecture/)
puts the layers in order: bronze to make data compatible with the stack, silver
to enhance it, gold to base decisions on.

---

## Can an LLM Answer Questions From Your Database?

That was the big 2026 build.
[Plug-and-play analytics](https://jalcocert.github.io/JAlcocerT/plug-and-play-data-analytics/)
puts LangChain in front of PostgreSQL, with a read-only user, sample databases
(Chinook, Northwind) and a UI that business users can actually use.

[Gen-BI](https://jalcocert.github.io/JAlcocerT/creating-a-generative-bi-solution/)
asks the next question: why are we still building dashboards for one-off
questions? After reviewing Rill and WrenAI, I built a custom PostgreSQL Gen-BI
powered by BAML. The lesson from WrenAI stuck: a **semantic layer**
(relationships, meanings, calculations) is what makes the answers right.
Then I ran a session where non-technical users built a similar tool in under
an hour.

The same idea is now inside the big platforms: [agents in Power BI and
Fabric](https://jalcocert.github.io/JAlcocerT/about-powerbi-and-fabric/).

---

## A Real Delivery: A Hospital Research Team

The [healthcare success
story](https://jalcocert.github.io/JAlcocerT/improving-healthcare-analytics/)
started with three questions: what's working, what's not, what's next? The
analysis worked. Shipping it didn't. GitHub Actions now builds the
containers, development and production have separate compose files, and every
version is traceable. My recommendation for next: automated SSL on their
internal domain.

---

## Telemetry and Geo Data: The Fun Datasets

- [Geospatial data and a GoPro](https://jalcocert.github.io/JAlcocerT/geospatial-data/):
  extracting GPS from video metadata after karting.
- [F1 data animations](https://jalcocert.github.io/JAlcocerT/f1-data-animated/):
  fastf1 gives car telemetry from 2018 and lap timing back to 1950, enough for
  data stories more interesting than some races.
- [Maps](https://jalcocert.github.io/JAlcocerT/geo-maps-and-data/) and
  [maps v2](https://jalcocert.github.io/JAlcocerT/geo-data-analytics/): geo
  analytics to help home buyers judge energy efficiency, with PostGIS, sun
  simulation in Blender, and how much direct sun the terrain takes away.

---

## Lessons From Six Years of Data Posts

1. **Fundamentals don't expire.** The 2020 SQL post is still the right start.
2. **Adoption is a people problem.** Storytelling, negotiation and requirements
   decide whether analysis gets used.
3. **Semantics beat models.** The LLM is the easy part; meaning is the hard part.
4. **Delivery is part of analytics.** The hospital team's bottleneck was
   shipping, not statistics.
5. **Use fun data to learn serious tools.** F1, karting and maps taught more
   than any tutorial dataset.

---

## FAQ

### Which BI tool should I learn first?

The one your target employer uses, usually Power BI. Then learn an open-source
one ([Superset, Metabase or
Redash](https://jalcocert.github.io/JAlcocerT/setup-bi-tools-docker/)) so the
concepts aren't tied to a vendor.

### Can business users query a database without SQL?

Yes, with an LLM over a read-only connection and a good semantic layer. See
[plug-and-play analytics](https://jalcocert.github.io/JAlcocerT/plug-and-play-data-analytics/)
and [Gen-BI](https://jalcocert.github.io/JAlcocerT/creating-a-generative-bi-solution/).

### What's the medallion architecture?

Bronze, silver, gold: land the raw data, enhance it, then publish a layer people
base decisions on. See [architecture D&A like a
pro](https://jalcocert.github.io/JAlcocerT/data-analytics-architecture/).

---

## Go Deeper

- **[Data & Analytics: Architecture &
  Stack](https://ebooks.jalcocertech.com/books/dna/)**: the stack from
  storage to pipelines, DDIA patterns, time-series data, and real stacks from
  the field.
- **[Managing Data Projects](https://ebooks.jalcocertech.com/books/managing-data-projects/)**:
  requirements, stakeholders and delivery, with case studies.

**Next in the series (29 January):** the business side, building a
one-person tech business in public.

Need analytics that people actually use? [Book a
call](https://cal.com/jalcocertech/consulting).
