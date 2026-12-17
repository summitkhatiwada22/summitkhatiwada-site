---
layout: page
title: seasonal-tiering-poc
description: A pre-registered test of whether forecasting seasonal demand beats reactive auto-tiering for cloud archive storage.
importance: 1
img: assets/img/project_images/seasonal-tiering-poc-cover.png
related_publications: false
---

[seasonal-tiering-poc](https://github.com/summitkhatiwada22/seasonal-tiering-poc) tests one claim: if an archive can forecast seasonal demand, it can keep data in the cheapest deep tier and bring it back before people ask for it, which should beat today's reactive auto-tiering.

**How I tested it**

- I wrote down the rules, including a wait-time limit, before looking at any results (pre-registration).
- I built a fee-accurate simulator and checked it against 24 hand calculations and the AWS Pricing Calculator. It matched all 24.
- I planted 48 bugs in it on purpose and the tests caught all 48. The project has 219 tests in total.

**Result**

A per-file policy was 39–54% cheaper on two datasets (Wikipedia and npm), but it failed the wait-time rule I had set in advance. The paper (v1.0) reports that result as it is.

**How it was built:** I set the question, the method and the rules, and I built it with Claude. The README says so. Walk through the [repo](https://github.com/summitkhatiwada22/seasonal-tiering-poc) for the code and the paper.
