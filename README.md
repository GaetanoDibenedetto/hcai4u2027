# HCAI4U 2027: workshop website (draft)

Website for **HCAI4U 2027, the 2nd Workshop on User Perspectives in Human-Centred AI**, proposed as a half-day workshop at [ACM UMAP 2027](https://um.org/umap2027/) (Chicago, June 9, 2027).

> **Status: draft for internal review.** The workshop proposal has not yet been accepted by UMAP; the decision is expected on January 15, 2027. Dates, format and organizers on the site are tentative. The page carries a `noindex` tag, so search engines do not list it.

**Live page:** https://gaetanodibenedetto.github.io/hcai4u2027/ *(once GitHub Pages is enabled)*

## The workshop in short

Subtitle: *Human-Centred User Modeling in Multi-Party and Shared Settings.*

User modeling usually starts from one person who chooses a system and is the one it models. In shared settings this assumption fails: ambient scribes in clinical consultations, meeting assistants in in-person meetings, smart speakers in homes and social robots in care homes model several people at once, including people who never chose them. HCAI4U 2027 asks how to model people in these settings so that everyone modeled can know about, inspect and contest it.

The page follows the workshop proposal: the four settings, the four roles a listening system models (primary user, co-present non-user, consenting resident, mentioned bystander), a worked meeting example, six topics of interest, the half-day program with the hands-on session *Modeled in the room*, the invited keynote, the call for papers, the organizers and the program committee, and the first edition (HCAI4U 2023). As on the 2023 site, the bar links straight to the key parts: Home (the logo), Call for papers (the button), Program, Keynote, Organizers, Committee and Past edition. The topics:

1. Awareness and consent
2. Scrutability and control
3. Bystander privacy
4. Bias in modeling from speech
5. Evaluation with all stakeholders
6. Modeling techniques

## Feedback

Comments on the scope, the roles or the topics are welcome. Open an issue, or write to Gaetano Dibenedetto directly.

## Repository

| Path | What it is |
|---|---|
| `index.html` | The whole site: one page |
| `content.md` | The page text in plain Markdown, for editing and review |
| `assets/` | CSS, JS and icons from the [taste-skill](https://www.tasteskill.dev/) kit, plus the photographs (`assets/img/`) |
| `credits.html` | Photograph sources and licences |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

To view it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Credits

The photographs are stand-ins from Wikimedia Commons, used under the licences listed in [credits.html](credits.html).
