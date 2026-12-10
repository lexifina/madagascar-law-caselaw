# Madagascar: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Madagascar's case law, which global-law reads at `madagascar/national/caselaw/`.

Decisions of Madagascar's courts, one file and one commit per decision, in decision-date order, each commit dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `hcc/<décisions|arrets|avis|deliberations>/<année>/` | Haute Cour constitutionnelle: décisions (D1 conventions, D2 exceptions d'inconstitutionnalité, D3 lois), arrêts (élections), avis, délibérations | hcc.gov.mg (the Court's own posts); Juricaf for decisions not on the Court's site |
| `cour-supreme/<année>/` | Cour suprême de Madagascar (Cour de cassation, Conseil d'État, Cour des comptes formations) | Juricaf (AHJUCAF) |
| `cour-de-cassation/<année>/` | Cour de cassation (Juricaf) | Juricaf (AHJUCAF) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the version it publishes (pseudonymised by its rules); PDFs are reproduced from their text layer, uncorrected; scanned PDFs without a text layer are not included (no OCR is run).

Currently: 3,752 decisions from 1969-01-14 to 2026-12-10, 85.7% of the 4,378 published by these sources (Juricaf Madagascar collection 3,222; Haute Cour constitutionnelle posts 1,229; less copies of the same decision); 626 held back (protected, no text layer, or no readable date). By court folder: cour-supreme 2,425, hcc 1,316, cour-de-cassation 11.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
