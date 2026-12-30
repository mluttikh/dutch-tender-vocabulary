# Findings

What building this vocabulary tells us about its tools, termloom and varda.

## Step 1: words first

40 terms and 9 questions, before there is any table. Made with termloom 0.17.0 and its changes until 0.18.0.

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| D1 | `import-csv` left out the Dutch scope notes and said nothing. The documentation promised the column `scope_note@nl`. The column `experts` had the same problem | Found it by reading a file | Fixed in 0.18.0: both are read, and it names every column that it doesn't know |
| D2 | A hint said that "agreement" is another name of *Contract*. But the text said "framework agreement", which is a term itself | Nothing | Fixed in 0.18.0 |
| D3 | `import-csv` had no columns for links to other vocabularies or for codes, and `import-sheet` had none for links. That was T4 with the trains. 34 of the 40 terms have such a link | A script on the Turtle files at first. Now everything is in one spreadsheet, and the terms are the same | Fixed in 0.18.0: columns such as `close_match` in both, and `codes` in `import-csv` |
| D4 | A link to ePO showed as a bare address. `termloom external add` would show the name, but it also stored ePO's definitions here, and those are under another license. That was T5 with the trains | ePO, the EU's procedure types and the W3C's Organization ontology are in `external/`, with only names and codes | Fixed in 0.18.0: `--names-only` |
| D5 | *Small or medium-sized enterprise* gets the hint that it may be two terms, because of "or" | Nothing | Perhaps nothing: it is only a hint |
| D6 | A question about rows, such as *How much was awarded?*, can only wait. termloom doesn't know that the tables will answer it | Wrote the questions down | Let a question name the table or measure that answers it |
| D7 | The website didn't show the Dutch scope notes. *Other languages* on a term's page had only the names and the definition | Nothing | Fixed in 0.18.0: it shows the scope note, usage rules and examples too |
| D8 | *Lot* never becomes a link in a definition, while *supplier* does. termloom skips words of three letters, as they often mean something else. Here a lot is one of the main terms | Nothing | Let a term say that its name may be linked |
| D9 | In a window of 1200 pixels, the picture of *Award value* is 12 pixels too wide, so the box *Framework maximum* is cut off until you scroll | Nothing | Let the picture shrink a little more |
| D10 | ePO comes in several files, and `external add` reads one | Joined the three files with a script | Accept several files for one prefix |
| D11 | All modules said *Controlled vocabulary*, though most terms had a related term, a translation and links. `termloom readiness` looks only one stage ahead, so it said "ready for metadata standard" | Set the stage of all three to *thesaurus* | Fixed in 0.18.0: the stages are gone. A module has an aim, and `termloom guide` counts what is in it |

What went well: the warning about one-sided contrasts found three terms that a reader could mix up with another one. The questions
*Which kinds of … are there?* were checked at once, without a query.

## Step 3: the ontology

23 classes, 26 properties and 11 procedure types as individuals, with 17 test sentences. 16 of the 17 held at first, and D12 is about the other one. The reasoners
HermiT and ELK find no problems.

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| D12 | The test *Every Lot is lot of exactly 1 Tender procedure* can't be checked. termloom reads "is" as *is a kind of*, and doesn't find the property *is lot of* | Left it, as the only test that doesn't hold | Look for a property that starts with "is" first |
| D13 | *Which kinds of procedure type are there?* had an answer, until the class *Procedure type* was made. Now termloom looks at the class only, which has no narrower classes. The kinds are its members, and narrower terms of the term | Left it | Use the members, or the terms, if the class has no narrower ones |
| D14 | A bid that is *made by exactly 1 organization* isn't allowed in OWL here, because the opposite, *made bid*, has a property chain. `termloom validate` says nothing | *At least one*, which also fits a consortium | Say so, also for the opposite of a property with a chain |
| D15 | The reasoner stopped on D14, and the message had only warnings of Java and not the cause | Knew the cause, because we made the mistake on purpose | Leave out those warnings and show the reasoner's own message |
| D16 | Seven warnings that the rows of a table are awards while *is lot of* is about lots. varda has the same ones: the lot of an award determines the tender, but the manifest doesn't say that the tender is about that lot | Nothing: see V14 of the tables | Follows from varda |
| D17 | A name and definition in Dutch can't be given with `add-class` and `add-property`, except by way of a term | Wrote the files with a script | A spreadsheet for classes and properties, or languages in the commands |
| D18 | A page says "Every Supplier is a Organization" | Nothing | "an" |
| D19 | The page of *Supplier* doesn't say that every supplier is a bidder. It follows from the rules, and the test sentence shows that termloom knows it | A test sentence | Show what follows, marked as such |
| D20 | *Never also* says "None" for *Supplier*, though an organization can never be a lot | Nothing | Show what a class has from its broader classes |

Repaired in termloom 0.18.0: D12–D15 and D17–D20. For D17 the commands got `--label-in` and
`--definition-in`. D16 is repaired in varda 0.9.0. One of the seven warnings was right: the notices of 7 tenders
name different products, so the product of a notice isn't surely that of the tender. The tables now say that the two are only related. All 17 test sentences hold now.

What went well: the tables asked for four terms, and `data requests` had them with their description. Answering them, taking them over in the tables and
seeing them used took a few commands.

## Step 4: all years, the words

Four new terms for the notices of 2016 to 2026: *IIB services procedure*, *Contract under a dynamic purchasing system*, *Time to contract* and *Hiring website*.

| | What happened | What we did here | What termloom could do |
|---|---|---|---|
| D21 | *IIB services procedure* is right for a notice of 2016, and wrong for one of today. Nothing can say so. *Deprecated* is something else: it tells people to stop using the term, also for old data | A history note says until when, in words | A term, or each of its codes, could say *in use from* and *until*. varda could then check a code against the date of a row |
| D22 | One term has two codes, for one procedure that got another name in 2021. The vocabulary can't say which code is the old one | A history note | The same as D21 |
| D23 | `termloom set` has no option for a code, so a new code meant writing in the file by hand | Wrote the line, and `check --fix` put it right | `--add code` |

**Repaired in termloom:** D23, `--add code`, in the next release. D21 and D22 wait until a second vocabulary needs them.

A fifth term came later, when the mart had to say which tenders to count: *Call for competition*. It says which procedure types have none, and for which one
nobody knows.

## What the ontology says

- **Buyer, bidder and supplier are roles.** An organization is a buyer because it buys in a tender procedure, and a supplier because it won an
  award. So it can be both, and nobody has to say so.
- **Every supplier is a bidder.** That isn't written anywhere. It follows: who won an award made the bid that the award accepts. We tried it with 50 awards
  from the tables, and HermiT found the three organizations that are both buyer and supplier.
- **A lot concerns its product code and every code above it.** That is a chain, so a question about construction also finds roads.
- **A framework maximum belongs to the lot** and not to an award, because it is for all suppliers together.
- **A bid is a class without rows.** The open data only counts them.

## The words themselves

- **An award has one lot and one winner.** That holds for all 15,419 awards of 2025.
- **An award value and a framework maximum are two things.** 659 awards of 2025 have both.
- **ePO's awarded value covers both.** For a framework agreement it means the maximum. So our *award value* is narrower, and links with
  *broader match*.
- **`requests` of TenderNed are bids.** Open procedures have the number too, and nobody asks to take part in those. In restricted
  procedures it is just as low.
- **A new name for the same procedure.** *Onderhandeling zonder bekendmaking* of 2018 is *Onderhandelingsprocedure zonder voorafgaande
  oproep tot mededinging* in 2025. It is one term with both names.
- **Six rare procedure types** came in with the tables, such as *Open house procedure*. Together they are 1.3% of the notices of 2025,
  but a code list has to hold every value.
