---
title: "Zeitwerk at Demo Day: write it down, date it, hand it to a witness"
slug: zeitwerk-demo-day
description: Slides from our final Prototype Fund presentation, and where Zeitwerk stands as the grant ends.
author: Basile Simon
date: 2026-12-02
image: /images/zeitwerk-demo-day-card.jpg
images: ["/images/zeitwerk-demo-day-card.jpg"]
include_footer: true
---

We closed our Prototype Fund period by presenting [Zeitwerk](https://zeitwerk.digitalevidencetoolkit.org) at Demo Day, at bUm in Berlin. The slides are [here (PDF)](/talks/zeitwerk-demo-day-2026.pdf).

![Basile Simon on stage at bUm, holding a microphone and presenting Zeitwerk](/images/zeitwerk-demo-day.jpg)
_Photo courtesy Prototype Fund_

In 1610, Galileo saw something odd about Saturn in this telescope. He wanted to be known as the first to see it, but whatever it was he also had to reckon with a relatively zealous Church with all things science.

The method he used to obfuscate his discovery _and_ date it was condensing it to 37 letters, and hand it to a witness – Kepler. Huygens, Hooke and Newton did much the same, and in 1995 Surety was printing a hash every week in the _New York Times_ classifieds.

Four centuries on, the same question still matters: _when did this exist?_ In our day and age, gen AI can fake almost anything in a minute, but one thing it can't do is go back in time. That's why a date is worth something! It helps us defend real footage against "you made this after the fact", and to let archives show their collections were there first.

## What we built

Zeitwerk follows Galileo's method, with 32 bytes:

- You send a witness the SHA-256 fingerprint of a file (never the file itself).
- Every hour, the witness sorts the fingerprints it received into one Merkle tree, signs the root and publishes the whole list.
- Mirrors keep copies of that list: on GitHub and Codeberg, and at the Guardian Project and Authentic Memory.

In June, the first problem [I wrote about](/news/five-small-problems-with-proving-when-something-existed/) was that with OpenTimestamps the receipt _is_ the proof – and receipts get lost. That's the one Zeitwerk fixes. Your receipt is arithmetic on a public list: lose it, and you can rebuild it from the file's hash and any copy of the list, offline, even once Zeitwerk itself is gone. And the anchor is no longer a blockchain but organisations, each signing with its own key.

## Where it stands

Two witnesses are live: ours since 12 November, and Olaia.eu's since 20 November. 

Unfortunately, and contrary to our initial hopes, cross-signing between witnesses didn't make this cut. It's our next roadmap item, along with publishing key rotations and working with RFC 3161 tokens and plain OpenSSL verification. 

## Be a witness

A witness costs 32 bytes an hour, a 512 MB machine and one TXT record in your DNS zone. If your institution would like to be one, write to `<hi@digitalevidencetoolkit.org>` or read more at [zeitwerk.digitalevidencetoolkit.org](https://zeitwerk.digitalevidencetoolkit.org).

Thank you to the Prototype Fund, the Projektträger and the ministry, to Matthieu at Archive Transparency, and to everyone in the cohort for a few months of inspiring work.
