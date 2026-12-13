# The Brief

**Your agent followed your instruction. It still did the wrong thing.**

A single HTML file that checks a request against the seven circumstances classical rhetoric says
make an account complete — who, what, where, by what means, why, how, when — and shows you which
ones you left out.

No model. No account. Nothing you paste is uploaded. Open `index.html` and the tool works, including
with the network cable out (the only network use is the demand counter described under Privacy).

```
git clone <repo> && open index.html
```

## Why

An agent that does the wrong thing is usually obeying an instruction that left something unsaid.
The missing part is invisible to the person who wrote it, because they knew what they meant.

The seven circumstances come from Cicero's *De inventione* and were drilled by medieval teachers as
the *septem circumstantiae*. A newsroom's "five Ws" is the same list, shortened. The method is
ancient, free to use, and implemented here in about sixty lines of plain JavaScript you can read in
one sitting.

*(Commonly credited to Quintilian. The traceable chain runs through* De inventione *— Aquinas cites
it directly — and no Quintilian passage carrying the list could be verified.)*

## What it does, honestly

It matches **wording**, not meaning. Three consequences, all easy to reproduce:

- **Implication fools it.** "so the support team stops getting these emails" registers as *why*;
  "to cut support load" does not.
- **It cannot rank.** A missing *when* on a throwaway script and a missing *why* on a refactor are
  weighted the same.
- **It cannot see a contradiction.** *"Don't change anything in production, just fix the deploy"*
  reads as complete. It is two instructions that cannot both hold.

If you want a number: on twelve requests I wrote as examples, the mean score was 2.2 of 7, and
*why* appeared in one of them. **That is a dozen hand-picked examples, two of them deliberately
written well as a control — it is an illustration, not a measurement of how people write prompts
in general.** Do not quote it as a statistic.

## Is there an AI version?

No. There is a written proposal for one — the single capability of showing the two different jobs
an ambiguous instruction could mean, before an agent silently picks one. It is described on the
page and clearly marked as not built. If that sounds useful, the page says how to tell me.

## Privacy

Nothing you paste leaves your browser. There is no cookie, no third-party analytics, and no font
fetched from a CDN. To measure whether anyone wants the AI version, the page loads a 1x1 image from
our own server (`leesotomedical.com/lab/b.gif`) up to three times: when the page opens, the first
"Read it" click, and a click on "I want the AI version". Each request carries only the event name,
the page name and an optional `src` link label; like any web request, the server log records your
IP address and browser (as does the Cloudflare front end). The click is counted even if you never send
the email, so it is an upper bound on real requests. That code is the last `<script>` block in `index.html` — it never reads the
text box. There is no `fetch`, `XMLHttpRequest` or `sendBeacon`.

## Licence

MIT. See `LICENSE`.
