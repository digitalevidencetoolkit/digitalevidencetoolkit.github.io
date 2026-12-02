---
title: "Archive Webpages with Proof of Integrity"
date: 2024-06-01
lastmod: 2026-12-02
description: "Archive webpages with proof of integrity. After our 2021 prototype, we had another go with evidx: signed web archives and a shared workflow for newsrooms."
tags: ["web-archiving", "browser-extension", "evidence-preservation", "cryptographic-proof"]
---

**We have had another go at archiving webpages with proof of integrity: [evidx, web evidence archiving for newsrooms](https://www.evidx.de/?campaign=dept-webpage-archiving).** It is a new product with a narrower audience, investigative journalists and their teams. 

Alongside capture, it takes on a different problem: how a newsroom organises, shares and publishes its sources together.

---

#### What evidx does

- ✅ **Captures the whole page, not a picture of it** – every request and response between your browser and the site is recorded in a [WACZ file](https://www.evidx.de/news/what-is-a-wacz-file?campaign=dept-webpage-archiving), so the page replays as it was, scripts and all, social media and logged-in content included.
- ✅ **Proves integrity from the moment of capture** – each capture is signed and timestamped, and a signed chain-of-custody log records everything that happens to it afterwards.
- ✅ **Fits the newsroom workflow** – organise captures into shared collections, deep-link to the exact highlight, and publish or embed a capture alongside your story.
- ✅ **Private by default** – captures are made on your machine. You decide what goes to your own server, and what to publish for others to verify.

Read [why a screenshot won't survive a legal challenge](https://www.evidx.de/news/beyond-screenshots?campaign=dept-webpage-archiving), follow the [step-by-step guide](https://www.evidx.de/news/how-to-use-evidx?campaign=dept-webpage-archiving), or [talk to the evidx team](https://www.evidx.de/contact?campaign=dept-webpage-archiving).

---

#### The 2021 prototype

The Digital Evidence Preservation Toolkit (DEPT) prototype was a one-click browser extension. It saved full pages, screenshots and metadata into a tamper-evident ledger, so that every capture carried a chain of custody from the first click.

![Architecture of the 2021 DEPT prototype](/images/architecture.png)

Its storage backend, AWS QLDB, reached end of support on July 31, 2025, and the prototype is now dormant. Its [documentation stays online](/tools/original-dept-prototype/).

---

**Stay informed**

Reach out to `<hi@digitalevidencetoolkit.org>` or subscribe to our newsletter:

<iframe src="https://digitalevidencetoolkit.substack.com/embed" width="100%" height="320" style="border:0px solid #EEE; background:white;" frameborder="0" scrolling="no"></iframe>
