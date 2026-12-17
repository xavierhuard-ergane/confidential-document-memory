# Confidential document memory: AI for your files, without giving your data away

*Designed and led by Xavier Huard. Status: December 2026.*

## The problem

A small or mid-sized company holds thousands of documents that make up its value: processes, drawings, quotes, prices, contracts, exchanges with customers. They are trade secrets. Law firms, notaries and private medical practices are also bound by professional secrecy.

Handing these documents to an online AI service exposes them. Doing without AI means searching and rereading by hand.

## The answer

The documents stay on site. The question asked determines the little that goes out, and the user sees all of it.

## Three principles, as the user sees them

- **Everything stays on site.** The company's documents are read, sorted and searched locally.
- **Nothing leaves unchecked.** Before any call to an online AI service, the user sees the exact text that will be sent, with names masked, and can remove a document.
- **Some documents never leave.** A document or a folder can be barred from leaving, permanently.

Masking is not anonymising. The tool does not replace the user's judgement; it puts the user in a position to exercise it.

## How the project is run

- **A managed project.** I set the requirements, chose between solutions and ran the tests. The code was written by an AI coding tool under my direction, the way one leads a team.
- **Recorded decisions.** Every choice is dated and explained, including failures and abandoned options.
- **Tests on fictitious files.** Quality is measured on invented files whose correct answers are known, never on someone else's data.
- **Honest status.** Every feature is marked as in use, tested or still to do.
- **Data governance first.** A log of what goes out, separate spaces for each client or department, and AI services chosen according to where they are hosted and which law applies.

## Where the project stands

- In daily use since autumn 2026 by its author, on his own archives.
- First [results](results.md) measured on fictitious files.
- Planned, not yet built:
  - access rights for each document, based on each person's role;
  - shared use by several people, from several workstations;
  - a ready-to-install box for use on site, with no IT setup;
  - summaries of a file or a group of files;
  - search refined by criteria, with a choice between a precise question and an overview;
  - help with filling in online forms and applications;
  - early detection of sensitive documents, before any question is asked;
  - an approval process for requests from outside.
- Next step: a pilot in a company or a professional firm, on a closed file, to measure the time saved.
- Compliance (trade secrets, professional secrecy, GDPR, the rules of each profession) will be reviewed by a lawyer before any deployment.

---

Text and images are licensed under [CC BY-NC-ND 4.0](LICENSE). See [NOTICE.md](NOTICE.md).
