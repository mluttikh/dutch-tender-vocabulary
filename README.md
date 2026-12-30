# Dutch Tender Vocabulary

What the words in the open data about Dutch public tenders mean: tender procedures, lots, bids, awards and the amounts in them.

**[Look the words up on the website](https://mluttikh.github.io/dutch-tender-vocabulary/)**

**Status: first draft.** An AI helped to write the names and definitions, and nobody who works with tenders has
checked them yet.

| Module | What is in it |
|---|---|
| Tendering | 35 terms: tender procedure, lot, bid, 12 procedure types and 7 kinds of notice |
| Awards and contracts | 13 terms: award, contract, award value, framework maximum |
| Parties | 7 terms: organization, and the roles it can have |

On top of the terms there is an ontology: 23 classes and 26 properties. In it, buyer and supplier are roles, so one organization can be both,
and a lot also concerns every product code above its own.

Every term has a name and a definition in English and Dutch. The kinds of notice and the procedure types also have
the code or name that TenderNed uses, so a database can take its code list from here. The questions that all this
must help to answer are in [`questions`](questions), and the tables that answer them in the
[Dutch tender mart](https://github.com/mluttikh/dutch-tender-mart).

## One word with two meanings

*Tender* is the whole procedure in TenderNed's data, and the offer of one company in the EU's ontology. Here it is neither:
the procedure is a **tender procedure** (*aanbesteding*), and the offer is a **bid** (*inschrijving*).

## Where it comes from

- The words are those of the [open data of TenderNed](https://www.tenderned.nl/cms/nl/aanbesteden-in-cijfers/datasets-aanbestedingen),
  under CC0. What rows can show, such as that an award has one winner, was checked in those of 2025.
- Terms link to the [eProcurement Ontology](https://docs.ted.europa.eu/EPO/latest/) of the EU (ePO, version 5.2.0) and to the EU's
  list of procedure types. We copy
  none of ePO's definitions: [`external/epo.ttl`](external/epo.ttl) has only the names that we link to, to show them beside a link.

This vocabulary is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([`LICENSE`](LICENSE)), except the names in
[`external`](external), which are the work of others. Those of [ePO](https://github.com/OP-TED/ePO) are © European Union, 2014, under
the [EUPL 1.2](external/EUPL-1.2.txt). The names of procedure types are © European Union, from the
[EU Vocabularies](http://publications.europa.eu/resource/authority/procurement-procedure-type).

To link to another name of ePO, add that name to `external/epo.ttl`. Don't run `termloom external add` for ePO: it brings
back the names of all of ePO.

This repository is the single source of truth for the vocabulary. It is stored as Turtle (RDF)
files, one term per file, and published as a website where anyone can browse it and give feedback.

## For domain experts

Open the website, find a term and use the buttons **Comment**, **Suggest a change** or
**Propose a narrower term**. No technical knowledge is needed. When a maintainer accepts your
suggestion (label `accepted`), a pull request makes the change, and the issue is closed once it is
published. If you may change the vocabulary
yourself, use **Edit this term** on a term's page.

A **review** asks you to check a set of terms: open it from *Reviews* on the website and click
**Looks good** or **Needs a change** for each term.

## For maintainers

```bash
pip install "termloom~=0.25.0"
termloom add module <id> --title "Title" --steward @github-user
termloom add term "Term" --module <id> --definition "..."
termloom sheet import glossary.csv --module <id>
termloom check --fix            # format the files, and find mistakes
termloom serve                  # build the website and open it locally
termloom edit                   # open the editor; changes are saved to the files here
termloom convert to protege -o ../all.ttl    # one file for Protégé etc.; then: termloom convert from ../all.ttl
```

A module that grows towards 800 terms should keep them in sub-folders by first letter, because GitHub
shows at most 1,000 files per folder: `termloom set <module> --layout by-letter` (`termloom check` warns in time).

**The editor.** `termloom edit` opens an editor in your browser: the terms of each module as a tree,
a form per term (name, synonyms, definition, place in the hierarchy, translations, status, links) and
a table to change many terms at once. It also moves terms to another module, deletes terms that were
never approved, and undoes saved changes. The **Ontology** tab has forms for classes (with their rules)
and properties, and checks while you type that every class can still have members. It writes the
same files as `termloom check --fix`.

The website has the same editor at `<site>/edit/`, for people without Python or Git: they sign in
with GitHub, each save is stored on their own branch, and *Submit for review* opens a pull request,
with the usual checks and preview website. They need write access to the repository.

To ask experts to review terms, add a file `reviews/<name>.yaml` and push it:

```yaml
title: Warehousing terms, first review
description: Please check that each term means what you'd expect.
deadline: 2027-01-31
reviewers: ["@alice", "@bob"]   # optional; they are mentioned in the tracking issue
terms:
  module: warehousing           # any of: module, status (e.g. draft), ids: [picking, packing]
```

The website then lists the terms with *Looks good* / *Needs a change* buttons, and a GitHub issue
tracks the progress; it is closed after the deadline. `termloom github reviews list` shows the campaigns.

## Setting up GitHub (once)

1. Create the repository on GitHub and push this folder to it.
2. Run `termloom github setup` (needs the GitHub CLI `gh`, logged in). It creates the labels the
   feedback forms use and serves GitHub Pages from the `gh-pages` branch, where the workflows put
   the website and a preview of every pull request.
3. Commit the change to `ontology.yaml`: `termloom github setup` stores the website's address in `site.url`.
4. Run `termloom doctor` to check that everything is in place; it explains what to change, and what
   to ask your GitHub administrators.

Later, for a newer termloom: install it on your computer and run `termloom upgrade` here. The website is built on GitHub, with
the version the workflows install, and this brings them along.

On company GitHub (Enterprise Cloud, `ghe.com` or your own server) see
<https://mluttikh.github.io/termloom/guides/admins/company-github/>: which branch rules work,
runner and package settings, and a checklist for the GitHub administrators.

Every change goes through a pull request. The checks format, validate and summarise the change in
plain language, and a preview website shows the proposal to reviewers; merging publishes the website. See `AGENTS.md` for the conventions.

## More about termloom

The documentation is at <https://mluttikh.github.io/termloom/>. Useful pages for this project:

- for the people you ask for feedback: [Taking part](https://mluttikh.github.io/termloom/guides/domain-experts/);
- for stewards: [Handle feedback](https://mluttikh.github.io/termloom/guides/stewards/feedback/) and
  [Accept suggestions](https://mluttikh.github.io/termloom/guides/stewards/suggestions/);
- if a check fails: [Validation rules](https://mluttikh.github.io/termloom/reference/validation-rules/).
