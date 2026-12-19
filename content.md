# HCAI4U 2027: content draft

Working title: **HCAI4U 2027: The 2nd Workshop on User Perspectives in Human-Centred AI.
Subtitle: Human-Centred User Modeling in Multi-Party and Shared Settings.**
Half-day workshop at ACM UMAP 2027, Chicago, June 9, 2027.

The page text in plain Markdown, for editing and review. It follows the workshop proposal (`main.tex`).

Navigation, as on the 2023 site: the logo (Home), Program, Keynote, Organizers, Committee, Past edition, and the button "Read the call for papers".

---

## Hero

**HCAI4U, a workshop at UMAP 2027**

A half-day workshop on user modeling in multi-party and shared settings, where AI models everyone in the room, not only its user. Chicago, June 9, 2027.

Button: Read the call for papers

---

## About the workshop

| | |
|---|---|
| Edition | 2nd |
| Conference | ACM UMAP 2027 |
| Place | Chicago |
| Date | June 9, 2027 |
| Format | Half day, in person |

User modeling usually starts from one person who chooses a system and is the one it models. In shared settings, this assumption fails.

Ambient scribes, meeting assistants, smart speakers and social robots model several people at once, including people who never chose them: participants who are not users, and bystanders who are only mentioned. These people often do not know what is inferred about them, or how to correct it.

HCAI4U 2027 asks how to model people in these settings so that **everyone modeled** can know about, inspect and contest it. We read these systems through the principles of human-centred AI: transparency, reliability, trustworthiness, privacy, fairness, and autonomy and human control.

We do not assume these systems should be deployed. Work showing when a listener should not model a person, or should not be used at all, is equally welcome.

The UMAP 2027 call lists conversational agents, health and wellbeing, LLMs for user modeling, and ethics among its topics. HCAI4U brings them together around one problem that none of them covers alone.

---

## Four settings where AI already listens

In each one, the system models people who never chose it.

1. **Clinical consultations.** Ambient scribes draft the visit note from what doctor and patient say. Thousands of clinicians already use them.
2. **In-person meetings.** Meeting assistants built for video calls are moving into meeting rooms, where they note who committed to what.
3. **Homes.** Smart speakers hear the whole household and its guests, including people who never set them up.
4. **Care homes.** Social robots share the rooms of residents, relatives and staff, and hear what each says about the others.

---

## Who is modeled in shared settings

Two questions place each person *p*: does *p* speak about themselves, and does *p* use the system?

| | ***p* uses the system** | ***p* does not** |
|---|---|---|
| ***p* speaks about themselves** | **Primary user**: a manager taking notes with an assistant; chatbots and recommenders, the classic setting | **Co-present non-user**: a team member in that meeting, a visiting relative, a guest heard by a smart speaker |
| **Others speak about *p*** | **Consenting resident**: described by nurses and relatives | **Mentioned bystander**: a colleague discussed while absent, a relative named in a consultation |

UMAP research on conversational recommenders and group modeling covers people who speak for themselves. HCAI4U focuses on the people who are **talked about**, and on those who never chose the system.

Being modeled without choosing the system sharpens long-standing UMAP concerns: scrutability, consent, fairness and explanation.

---

## One meeting, three roles

A manager uses a meeting assistant to take notes, and everyone in the room is told it is on.

- **Primary user.** The manager chose the assistant and reads its notes.
- **Co-present non-users.** The team is told about the recording, not about what is inferred from it, and can hardly object to the manager's tool.
- **Mentioned bystander.** "Marco is behind again, the cluster was down all week." The notes may keep that Marco is late and drop why. Marco was not in the room and cannot correct it.

Diagram: Meeting → Meeting assistant → Manager (reads the notes), Team (told, not asked), Marco (absent, never told).

Across meetings, such claims add up to a profile of who delivers and who delays.

---

## Topics of interest

Conversation and speech come first. Vision and ambient sensing in shared spaces, such as cameras on social robots, are also in scope.

- **Awareness and consent.** Of co-present non-users and mentioned bystanders; power gaps between manager and employee, clinician and patient, parent and child.
- **Scrutability and control.** Inspecting, correcting and contesting models built from conversation, also for people without a screen.
- **Bystander privacy.** Legal bases when consent is impractical, data minimization, forgetting; the GDPR and the AI Act as requirements.
- **Bias in modeling from speech.** Unequal recognition and attribution errors across accents, ages and speaking styles.
- **Evaluation with all stakeholders.** Criteria for each role; field studies in workplaces, homes and care; simulated conversations.
- **Modeling techniques.** Extracting and attributing claims in multi-party speech; conflicting and outdated claims; when a listener should intervene.

Our goal is a shared research agenda and an evaluation checklist that judges these systems from the perspective of every person they model.

---

## Half-day program

Wednesday, June 9, 2027, in person. Each paper gets a discussant, the author of another accepted paper.

| Time | Activity |
|---|---|
| 10 min | Welcome and framing |
| 40 min | Invited keynote (links to the keynote section) |
| 40 min | Papers I: awareness, consent, control |
| 30 min | Coffee break |
| 35 min | Papers II: modeling, care, evaluation |
| 35 min | Hands-on: Modeled in the room |
| 20 min | Synthesis: evaluation checklist and next steps |

---

## Invited keynote

A 40-minute keynote opens the day and frames the discussion, on scrutable user models or bystander privacy.

- **Time.** 40 minutes, right after the welcome, on June 9, 2027 (UMAP sets the morning or afternoon slot).
- **Topic.** Scrutable user models or bystander privacy.
- **Speaker.** To be confirmed.

---

## Call for papers and dates

Papers use the CEUR-WS template, are submitted through EasyChair and appear in the joint UMAP 2027 workshop proceedings on CEUR-WS.

**What to send**

- **Full papers.** Up to 10 pages.
- **Short and position papers.** Up to 5 pages, including critical and legal analyses.
- **Resource and demo papers.** Up to 5 pages on datasets, annotation schemes, prototypes or evaluation protocols.
- **Provocations.** One-page statements outside the proceedings, reviewed by the organizers, that open the closing synthesis.

**Dates, 11:59 pm anywhere on Earth**

| | |
|---|---|
| Paper submission | April 2, 2027 |
| Notification | April 26, 2027 |
| Camera-ready | May 14, 2027 |
| Workshop day | June 9, 2027 |

Single-blind review, at least three reviews per paper. One author of each accepted paper presents in person.

---

## Hands-on session: Modeled in the room

Groups of four to six role-play a short scripted meeting, a project meeting or a care-team handover, with fictional characters.

- **Role-play.** A prototype listens and builds a profile of every character, including those only mentioned.
- **Label.** Each group marks the claims about its characters by source and by correctness.
- **Decide.** Which claims should exist at all, and which the person concerned should see or correct.
- **Draft.** The findings shape an evaluation checklist that participants can co-author afterwards.

No attendee is profiled: audio is processed offline and never stored, and groups may use a pre-recorded version instead of speaking. Scripts, guidelines and labelled claims go to a public repository.

---

## Organizers and program committee

Ernesto William De Luca, Erasmo Purificato and Ludovico Boratto co-organized HCAI4U 2023 and co-edited its proceedings and the journal special issue that followed.

**Program committee.** The committee draws on members of the 2023 edition and on the user modeling, conversational AI, health informatics and privacy communities. Members are listed here once they have agreed.

- **Ernesto William De Luca.** Otto von Guericke University Magdeburg and Leibniz Institute for Educational Media | Georg Eckert Institute. <br />Founder and chair of HCAI4U.
- **Erasmo Purificato.** European Commission, Joint Research Centre, Ispra. <br />Co-organizer of HCAI4U 2023.
- **Ludovico Boratto.** University of Cagliari. <br />Co-organizer of HCAI4U 2023. <br />Program Co-Chair of UMAP 2027.
- **Het Darshan Mehta.** Otto von Guericke University Magdeburg and Georg Eckert Institute.
- **Alessandro Petruzzelli.** University of Bari Aldo Moro.
- **Gaetano Dibenedetto.** Otto von Guericke University Magdeburg. Main contact: gaetano.dibenedetto@ovgu.de

---

## The first edition, HCAI4U 2023

The workshop first met in Turin and grew into a journal special issue of the same name.

- **Date and place.** September 20, 2023, in Turin, with CHItaly 2023.
- **Program.** Five papers and a keynote by Mirko Marras, University of Cagliari: "User Perspectives in Fair Recommender Systems: A Paradigm Shift".
- **Proceedings.** [CEUR-WS Volume 3502](https://ceur-ws.org/Vol-3502/)
- **Special issue.** In the *International Journal of Human-Computer Studies*, 2025.
- **Chairs.** Ernesto William De Luca, Erasmo Purificato, Ludovico Boratto, Stefano Marrone and Carlo Sansone. [See the 2023 website](https://sites.google.com/view/hcai4u2023/)

---

## Close

**Send your paper by April 2, 2027.** The workshop meets in person in Chicago on June 9, 2027.
