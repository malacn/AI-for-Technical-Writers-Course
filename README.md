## Session 5 – BizCircle documentation portfolio

Create release notes and a knowledge base article set for BizCircle, a professional network for business owners and startup founders, using the BizCircle PRD as the source of truth. Apply AEO and SCO practices, constrain style and structure, and fact-check AI drafts against the PRD before publishing.

Use the following instructions to complete the assignment:

1. Read the BizCircle PRD and identify the P0 features included in the first public release.
2. Generate release notes for the v1.0 launch with only the P0 features.
3. Create knowledge base articles for each P0 feature group using a consistent template.
4. Apply AEO and SCO practices: question-shaped headings, direct answers, self-contained paragraphs, and extractable facts.
5. Constrain style: avoid generic filler, false balance, fake citations, and listicle padding.
6. Fact-check AI drafts against the PRD: verify claims, dates, numbers, and operational details.
7. Add disclosures for AI use and named human responsibility.
8. Remove sections that do not apply to a first launch, such as upgrade steps for general users.

### Assignment tasks

- [BizCircle Release Notes v1.0](docs/bizcircle-v1-0-release-notes-professional-network-for-business-owners.md) — Release notes for the first public launch with only P0 features.
- [How to verify your business on BizCircle](docs/verify-business-account.md) — Account creation and business verification for the first P0 feature group.
- [Set up your BizCircle profile and Business Page](docs/setup-profile-business-page.md) — Member profile and Business Page setup.
- [BizCircle Connections: Send, Accept & Manage Requests](docs/connect-manage-connection-requests.md) — Connections, following, blocking, and reporting.
- [Create a BizCircle post and control who can comment](docs/create-post-comment-permissions.md) — Posts, feed, audience settings, and comment permissions.
- [Send messages and manage requests on BizCircle](docs/messaging-message-requests.md) — One-to-one and group messaging, message requests, and conversation controls.
- [How to report content and stay safe on BizCircle](docs/report-content-safety.md) — Reporting, blocking, hiding, muting, and moderation outcomes.
- [How to send and respond to proposals on BizCircle](docs/send-respond-proposals.md) — Structured proposals, counter-proposals, and rate limits.

### Observations and refinements

The following observations came from testing AI drafts against the quality principles and from repeated review of each article. Each observation lists the issue found and the refinement applied.

* **Fact-checking and source grounding**

  - The first article included unverified operational details that were not in the PRD: `app.bizcircle.com`, `support@bizcircle.com`, "no limit on re-applications," and "repeated failed attempts may be reviewed more carefully." These read as real but were invented.
  - Refinement: removed or replaced unverified contact and URL details with approved links, and removed policy claims that the PRD did not support. Fact-check every claim, date, number, and operational detail against the PRD before publishing.

* **Numbers without context**

  - The article stated "under 24 hours" as if it were a service guarantee. The PRD lists it as a 12-month success metric, not a current SLA.
   - Refinement: reworded the number as a "median decision time target" so readers understand it is a goal, not a promise.

* **Promotional and generic filler**

   - The opening used positioning language such as "higher-signal network" and "actual decision-makers." This is marketing copy, not sourced analysis or lived experience.
   - Refinement: replaced promotional framing with a direct statement of what the feature does and who it is for. Remove generic filler and add sourced analysis instead.

* **Named responsibility and AI disclosure**

  - No article had a byline, reviewer name, approval date, last-updated date, or AI-use disclosure.
  - Refinement: add a byline, reviewer name and role, approval date, last-updated date, and a disclosure line such as "AI-assisted draft; fact-checked and approved by [name/role]."

* **Correction path**

  - The articles ended with a support contact only and had no way to report an error.
  - Refinement: add a "Report an error" or feedback link so corrections can be tracked and quality can be measured over time.

* **AEO and SCO structure**

 - Early drafts had statement headings and long paragraphs that were hard for answer engines to extract.
  - Refinement: use question-shaped headings, lead with a direct answer, keep paragraphs self-contained, and present facts in text and tables rather than screenshots.

* **Heading style**

 - Headings mixed imperative, sentence case, and question forms across articles, which made the knowledge base inconsistent.
 - Refinement: use imperative tone for procedure headings, sentence case for all headings, and noun form for information sections such as "Frequently asked questions" and "Related articles."

* **Admonitions**

  - Early drafts stacked notes, tips, and warnings one after another, which made the page noisy and broke the reading flow.
  - Refinement: make each admonition part of the procedure it belongs to, either in the introduction, inside the relevant step, or in the end result. Do not add admonitions for the sake of adding them.

* **UI terminology**

  - Drafts used "choose" for on-screen controls, which conflicts with the interface label.
  - Refinement: use "select" for any UI element, and keep UI labels in bold so readers can match them to the screen.

* **Voice and tense**

  - Drafts mixed passive voice and past tense, which read as uncertain and inconsistent.
  - Refinement: use active voice, simple present tense, and second person throughout.

* **Prerequisites**

  - Readers met verification requirements only at the step where they needed them, which caused abandonment and support questions.
  - Refinement: add a short "Gather your prerequisites" section before the procedure and keep the how-to detail in the step where readers act on it.

* **Release notes scope**

  - The release notes included "Upgrade steps" for a first launch, which does not apply because there is no earlier public version.
  - Refinement: remove upgrade steps for general users and replace them with a short "Beta and waitlist transition" section, or drop the section if no beta audience exists.

* **Duplicate content**

  - FAQs repeated details already covered in the main procedure, which bloated the page.
  - Refinement: keep FAQs only for edge cases and remove any answer that duplicates the procedure. Remove the "Quick answer" callout when it does not help search or answer generation.