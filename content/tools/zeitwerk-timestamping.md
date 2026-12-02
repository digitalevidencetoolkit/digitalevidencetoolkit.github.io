---
title: "Zeitwerk — Trusted timestamps without the blockchain"
date: 2026-01-01
description: "Zeitwerk is a free, open-source timestamping service: independent witnesses sign and publish every fingerprint, every hour, so a lost receipt can be rebuilt from the public record. No cryptocurrency involved."
tags: ["timestamping", "open-source", "integrity", "evidence-preservation"]
---

In our constituencies, proving that a file existed exactly like this before a potential controversy is a requirement.

_"I owned a copy of this file at this date,"_ I want to be able to say to a court.

**Timestamping is how you prove this — and as AI-generated content erodes baseline trust in digital media, it's becoming critical infrastructure for democracy.**

**We find today's options somewhat inadequate: legal notaries are expensive and inaccessible, commercial services create vendor lock-in, and Bitcoin-based solutions tie essential infrastructure to an energy-intensive system with volatile governance.**

<style>
.zeitwerk-intro { display: flex; align-items: center; gap: 2rem; margin: 1.5rem 0; }
.zeitwerk-intro img { width: 50%; flex-shrink: 0; }
.zeitwerk-intro p { margin: 0; }
@media (max-width: 600px) {
  .zeitwerk-intro { flex-direction: column; gap: 1rem; }
  .zeitwerk-intro img { width: 80px; }
}
</style>

<div class="zeitwerk-intro">
  <img src="/images/logo-zeitwerk.png" alt="Zeitwerk logo" />
  <p><b>Zeitwerk</b> is a free, open-source timestamping service. Independent organisations run <b>witnesses</b> that sign every fingerprint they receive, every hour, and publish the whole list for anyone to copy – with no cryptocurrency dependency.</p>
</div>

---

#### How it works

```
You hash a file            →    a 32-byte SHA-256 fingerprint
                                    ↓
                           Each witness sorts an hour's
                           fingerprints into one tree
                           and signs the root
                                    ↓
                           The whole list is published,
                           and copied by others
                                    ↓
                           Lost your receipt? Rebuild it
                           from the hash and any copy
```

You only ever send the fingerprint / the hash, and obviously never the file itself. Even if Zeitwerk itself is gone, you can rebuild a lost receipt offline from the file's hash and any copy of the list, because your receipt is mere arithmetic on a public list. 

---

### How it compares

<style>
.zw-features {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 1rem 0 1.5rem;
}
.zw-features span {
  background: #f0f0f0;
  border-radius: 2em;
  padding: 0.3em 0.9em;
  font-size: 0.9em;
  white-space: nowrap;
}
.zw-competitors {
  margin: 0.5rem 0;
  padding-left: 1.5rem;
  list-style: none;
}
.zw-competitors li {
  padding: 0.4em 0 0.4em 0.5rem;
  border-top: 1px solid #eee;
  font-size: 0.9em;
  list-style: none !important;
}
</style>

<div class="zw-features">
  <span>✅ No cryptocurrency</span>
  <span>✅ Independent witnesses</span>
  <span>✅ Rebuildable receipts</span>
  <span>✅ Self-hostable</span>
  <span>✅ Free and open source</span>
</div>

**The alternatives:**

<ul class="zw-competitors">
  <li><strong>OpenTimestamps</strong> — self-hostable and free, but Bitcoin-dependent, and if you lose the receipt you lose the proof</li>
  <li><strong>eIDAS Qualified Timestamps</strong> — no crypto, but centralised, proprietary, costly, and legally privileged in court (Zeitwerk complements rather than replaces it)</li>
  <li><strong>OriginStamp, Chainpoint</strong> (now defunct) — commercial services, varying crypto use, no federation</li>
  <li><strong>Certificate Transparency</strong> — federated and free, but scoped to TLS certificate infrastructure only</li>
</ul>

A side-by-side comparison with RFC 3161, OpenTimestamps, Authentic Memory and Archive Transparency is in the annex of our [Demo Day slides (PDF)](/talks/zeitwerk-demo-day-2026.pdf).

---

#### Who is it for?

Researchers · Archivists · Software maintainers · Journalists · Public institutions · Developers integrating timestamping into their tools

---

#### Status

Zeitwerk v0 is live, with two witnesses: ours since 12 November 2026, and Olaia.eu's since 20 November. Our record is copied on GitHub and Codeberg, and mirrored by the Guardian Project and Authentic Memory. See them live at [zeitwerk.digitalevidencetoolkit.org](https://zeitwerk.digitalevidencetoolkit.org).

Next: cross-signing between witnesses, publishing key rotations, and working with RFC 3161 tokens and plain OpenSSL verification.

Zeitwerk was funded by the [Prototype Fund](https://prototypefund.de) (2026 cohort). We presented it at Demo Day: [write-up and slides](/news/zeitwerk-demo-day/).

![Basile Simon on stage at bUm, holding a microphone and presenting Zeitwerk](/images/zeitwerk-demo-day.jpg)
_Photo courtesy Prototype Fund_

#### Be a witness

A witness costs 32 bytes an hour, a 512 MB machine and one TXT record in your DNS zone. If your institution would like to be one, write to `<hi@digitalevidencetoolkit.org>`.

---

**Stay informed**

Reach out to `<hi@digitalevidencetoolkit.org>` or subscribe to our newsletter:

<iframe src="https://digitalevidencetoolkit.substack.com/embed" width="100%" height="320" style="border:0px solid #EEE; background:white;" frameborder="0" scrolling="no"></iframe>
