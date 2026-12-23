# ICLR Authors Atlas

**Open the atlas: https://atlas-science.github.io/ICLR_atlas/**

A map of the people of **ICLR, the International Conference on Learning Representations**: one of the largest yearly
meetings on machine learning. A *representation* is the way a computer describes a thing to itself. For example, a photo is
millions of coloured points, but a network can learn to describe it in a few numbers: "there are ears, whiskers and a tail".

- Every circle is a person who took part in ICLR.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ICLR papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

Every ICLR from the first one in 2013 to 2026. The exact numbers of the current build are in
[`data/stats.json`](data/stats.json).

- **Papers**: the papers of the conference, with the *Workshop Track* (2013-2018), the *Tiny Papers Track* (2023, 2024) and
  the *Blogpost Track* (since 2022). The person card names the track.
- **Journal papers**: papers of journals that were shown at the conference (since 2023). They have a label and are counted
  apart from the papers.
- **Programmes**: oral sessions, session chairs, invited talks and panels.
- **Workshops**: 128 workshops that were held only together with ICLR. Each has its own organizers and its own map; the list
  is in [WORKSHOPS.md](WORKSHOPS.md). 33 more met also with other conferences: they are in
  [ML-Workshops_atlas](https://github.com/ATLAS-science/ML-Workshops_atlas).

## Where the data come from

- [dblp](https://dblp.org/db/conf/iclr/), the computer science bibliography (dump read on 2026-12-23, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [iclr.cc](https://iclr.cc/), the site of the conference: the programmes of all years, and the lists of papers. Every
  year was compared with them on 2026-12-23, and the works dblp lacks were added (`data/sources/extra-iclr.tsv`).
- [openreview.net](https://openreview.net/): the pages of the workshops at iclr.cc link to the accepted papers there.
- The [Blogpost Track](https://iclr-blogposts.github.io/) and its pages of every year.

## What is missing

- The session chairs of 2013-2016, 2018, 2019, 2023 and 2026: the programmes do not name them.
- Workshops: the papers of some of them (their pages do not name them; the page of the workshop says which years).
- Some author names of the works that dblp lacks fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/ICLR_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page; `docs/parts/`: its data in small parts, loaded when you come closer or choose a person (`tools/atlas_parts.py`) |
| `data/programs/iclr<year>.txt` | the papers and the programme of one conference, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/extra-iclr.tsv` | the works dblp lacks |
| `data/sources/workshop-*.tsv`, `hosts.tsv` | the workshops and what was given there |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_dblp.py` | writes the programme files |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
