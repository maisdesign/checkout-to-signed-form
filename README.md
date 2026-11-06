# From checkout to signed document

*Automating the collection of signed documents after a WooCommerce purchase: a case study by
Marco Cardia.*

[Versione italiana](README.it.md)

> Anonymised case study. The organisation, its sites, products, services and people have been
> replaced with generic descriptions; the names of the public technologies used are kept. No
> production code or customer data is included.

## The problem

An organisation sells services online through a WooCommerce site ("the shop"). For many
services, buying is not enough: the customer must also fill in and sign a **document required
to complete the service**. Before the project:

- personal details were collected separately, often on paper or by email;
- the office copied order data by hand into the PDF forms;
- signing and collecting the signed forms was a chain of emails;
- the site's customisations lived as code snippets stored in the database, with no version
  history, no diff and no tests.

Goal: the customer buys, enters their details once at checkout, and the right form reaches the
office **already filled in**, ready for the electronic-signature request; signed forms are filed
automatically.

## Architecture

```
 WooCommerce checkout             Google Apps Script                    Google Drive
 ┌──────────────────┐  webhook   ┌──────────────────────────┐   PDF    ┌────────────────┐
 │ modular plugin   │──────────▶ │ doPost: checks token,    │────────▶ │ "To sign"      │
 │ (customer fields,│  order     │ picks the form for each  │          └───────┬────────┘
 │  form item on    │  JSON      │ line, fills the AcroForm │  email           │ e-signature
 │  the order line) │            │ PDF, notifies the office │──▶ office        │ (requested by hand)
 └──────────────────┘            └──────────────────────────┘                  ▼
                                 periodic job:                         ┌────────────────┐
                                 detects signed copies and moves ────▶ │ "Signed"       │
                                 them                                  │ + originals    │
                                                                       └────────────────┘
```

### 1. A WordPress plugin made of switchable modules

All of the site's custom features live in **one plugin** versioned in git. Inside it, a
**module registry**: each feature (checkout fields, payment rules, accessibility fixes, SEO
structured data, webhook retries...) is a file of its own with a registry entry that declares
its area, name, description, what happens when it is switched off and whether it needs
WooCommerce. An admin page shows one switch per module.

Registry rules (illustrative pseudo-code, not the original code):

```text
enabled = read_option("modules") ; if it is not a map -> everything off   # safe state
for each module in the registry:
    if enabled and (does not need WooCommerce or WooCommerce is active):
        load the module file
# a NEW module always ships switched off;
# a module split from an enabled one inherits "on" until the settings are saved
```

In practice: deploying is "copy the folder", rolling back is "flip the switch" (or "deactivate
the plugin": everything off in one move), and the difference between staging and production is
a `git diff`.

### 2. The webhook

WooCommerce sends the order to an Apps Script web app on every update. The script:

- rejects calls without the shared token (the token lives in the script properties, never in
  the code);
- only acts on useful order states (paid, or waiting for a bank transfer);
- is **idempotent**: a per-order, per-line log written under a lock prevents second PDFs and
  second emails when WooCommerce redelivers the same order;
- keeps only the order fields needed for the form and the email.

On the site side, a plugin module retries failed deliveries and an order action lets the
office ask for the form to be regenerated.

### 3. Filling AcroForm PDFs

Each service is linked to a PDF template and to an "item" (which box to tick). The link is made
without touching code: from a drop-down in the product page, or from a spreadsheet that wins as
an override. The script opens the template from Drive and fills it with **pdf-lib**, by
AcroForm **field name** (a few leftover positions on one template are still written by
coordinates). Several lines of the same order that land on the same form are
**merged into a single PDF** with several boxes ticked, with deterministic log keys so
redeliveries create no duplicates.

Many of the third-party templates were **broken** (same-name fields on different pages ticking each
other, overlapping widgets, "ghost" widgets attached to pages that no longer exist, fields not
registered in the AcroForm, templates with no fields at all). One-off repair scripts fix their
structure without changing a single pixel of the pages. A template missing the fields the code
expects **stops** the filling with a clear error instead of producing a wrong PDF.

### 4. E-signature and filing

The signature request stays a manual step for the office (Google eSignature). Signature fields
are placed **once** on the template: every PDF filled from it inherits them in position.

A periodic job moves signed files from "To sign" to "Signed", detecting them in two ways:

1. **confirmation email** from the signing service, read-only and accepted only when authentic
   (single sender, and every `Authentication-Results` header from the mail server showing DKIM
   and DMARC pass, compared in full);
2. **file content**: the signed copy contains more `/ByteRange` occurrences (an `adbe.pkcs7`
   signature appended as an incremental update) than the original; sizes are compared first so
   copies still pending are not read, and the original only counts if the script logged it as
   its own and it predates the copy. This is a heuristic: it does not cryptographically verify
   the signature or the signer's identity.

## Decisions and trade-offs

| Decision | Rejected alternative | Accepted cost |
|---|---|---|
| Database snippets → one plugin with switches | Keep the snippets | Old internal names kept, so switch states are not lost |
| Checkout fields defined in code, generated from a configuration export | Configure them in a third-party plugin's UI | Changing a label in that UI no longer has any effect (the page says so) |
| Server-side validation of the options available at checkout | Rely on a paid feature of a third-party plugin | One more rule to maintain when that plugin updates |
| New modules switched on in production one or a few at a time, with the switch-off command ready | Switch everything on together | More steps, but a problem is traced straight back to the module that caused it |
| Signed files detected from content **without** automatic recovery of interrupted runs | Automatic recovery | Worst case is a stuck file, logged and fixed by hand: after review, the simpler solution was chosen |
| Manual signature request | Automate it | One more human step, but no unverified automation towards the customer |
| Service → form mapping from a sheet / product page | Map in code | Sheet rows are validated: a wrong row produces a "no automatic form" warning instead of a wrong PDF |

Decisions are recorded as short ADRs (context, options, decision, consequences, how to go back).

## Results

Orders of magnitude, rounded on purpose:

- **over 150 plugin versions** in about six weeks, each with a changelog line;
- **around seventy modules** that can be switched on individually, in eight areas (checkout,
  accessibility, interface, payments, SEO, catalogue, orders and documents, maintenance);
- **over 100 test files** for the plugin and about fifteen for the script; the CI gate runs
  every PHP bench and most of the Node tests;
- **about ten architecture decisions** written as ADRs;
- **over 600 commits**, more than 200 of them reaching the main branch through a pull request;
  **hundreds of issues** tracked;
- **documented rollback procedures** for interventions on the sites, with data backups and
  restore instructions.

There are deliberately no business numbers (orders, revenue, office time): they were not
measured in a publishable way.

## How it was built

One person, coordinating several AI agents from the command line: Claude Code as orchestrator,
Gemini (through the agy CLI) writing most of the code in isolated git worktrees, OpenAI Codex as a read-only
reviewer, beads for issue tracking. The method is packaged as
[Gatecraft](https://github.com/maisdesign/gatecraft), a Claude Code skill: multi-agent
orchestration where "done" is never evidence. Details in [METODO.md](METODO.md).

## In this repository

- [README.it.md](README.it.md): this page in Italian.
- [METODO.md](METODO.md): the multi-agent way of working and its safety rules (Italian).
- [RIUSABILE.md](RIUSABILE.md): parts that could become generic modules, with effort estimates (Italian).
- [COLLOQUIO.md](COLLOQUIO.md): what I would talk about in an interview: challenges, mistakes fixed, lessons (Italian).
- [CONTROLLO-SEGRETI.md](CONTROLLO-SEGRETI.md): the checklist run before every publication (Italian).

No code is included yet. Reusable parts will be rewritten from scratch with fake data.

## Licence

Texts: [CC BY 4.0](LICENSE). Code added later: MIT.
