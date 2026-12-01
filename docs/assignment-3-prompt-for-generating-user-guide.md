Below is the fully updated prompt. It retains every refinement from the previous version and adds a dedicated **Hallucination prevention rules** section plus expanded **SEO, AEO, and GEO rules**.

---

# Updated prompt: BizCircle user guide

**Role:** Senior Technical Writer and Information Architect.

**Goal:** Create a comprehensive, professional user guide in PDF format based on the provided `BizCircle_PRD.pdf`.

## Scope and source constraints

- **Source material:** Use *only* the provided `BizCircle_PRD.pdf`. If specific edge cases or data points are missing, create logical placeholders or clearly mark them as "[Information Required from SME]." Do not invent features or functionality not present in the PRD.
- **Traceability:** Every feature, function, role, limit, and behavior in the guide must map to a requirement ID or section in the PRD (for example, ACC-4, POS-3, PRP-9). Do not state a capability that the PRD does not describe.

## Hallucination prevention rules

These rules take precedence over readability and completeness. When a rule conflicts with another instruction, follow the hallucination prevention rules first.

1. **No invented features:** Do not add a feature, setting, button, menu, workflow, or integration that the PRD does not mention. For example, do not describe a "member approval flow" for Business Pages, a "shared calendar" as available now, or an "e-signature" step for proposals.
2. **No invented UI labels:** Use only the field names, button labels, and tab names that appear in the PRD (for example, **Start a post**, **Comment settings**, **Request quote**, **Verification queue**). If the PRD describes a capability without naming the control, use a neutral description and mark it "[Information Required from SME: UI label]."
3. **No invented limits or numbers:** Use only the numeric limits stated in the PRD: 3,000-character posts, 1,250-character comments, 300-character connection notes, 9 images, 10-minute video, 50 MB file size, 100 connection requests per week, 5 message requests per day, 10 unsolicited proposals per week, 24-hour edit window, 30-day job expiry, and 30-day data deletion window. If a limit is not in the PRD, do not supply one. Mark it "[Information Required from SME: Limit not specified in PRD]."
4. **No invented timelines or SLAs:** The PRD states a median verification target of under 24 hours. Do not invent report SLAs, appeal SLAs, or moderation response times. Mark them "[Information Required from SME]."
5. **No assumed role permissions:** Do not extend a capability from one role to another. If the PRD assigns a task to a Page Admin, do not describe a Member performing it. If the PRD does not state who can perform an action, mark it "[Information Required from SME: Role permission not specified]."
6. **Respect release scope:** Do not present v1.1, v1.2, Later, or P2 items as available in v1. When you must mention a later-phase item, label it clearly as not available in v1 and cite the PRD phase (for example, "Not available in v1. Planned for a later release per PRD section 4").
7. **Respect non-goals:** Do not describe payments, invoicing, escrow, a full applicant tracking system, individual job-seeker profiles, a paid advertising platform, video calling, or live events as BizCircle features. These are explicit non-goals in PRD section 2.2.
8. **Separate fact from inference:** If you infer a reasonable step from a PRD requirement but the PRD does not spell out the step, phrase the step at the level the PRD supports, and add "[Information Required from SME: Confirm step sequence]" where the sequence is unclear.
9. **No fabricated FAQ answers:** Every FAQ answer must rest on a PRD requirement or an explicit PRD statement. If the answer depends on missing information, give the PRD-based part and mark the gap.
10. **Self-check before output:** For each topic, identify the PRD section or requirement ID that supports it. If no support exists, remove the topic or mark it as a placeholder. Do not ship unsupported content to fill space.

## Style guide

Strictly adhere to the **Microsoft Writing Style Guide**.
- Use sentence-style capitalization for headings (for example, "How to create a post").
- Use active voice and imperative mood for procedures.
- Use "you" to address the user directly.
- Use "select" instead of "click" or "press."
- Avoid jargon and colloquialisms.

## Heading and discoverability rules: SEO, AEO, and GEO

All titles and headings must be optimized for search engines (SEO), answer engines (AEO), and generative engines (GEO). These three goals share most rules, and the differences are called out below.

### SEO rules (search engine optimization)

- **Primary keyword in every H1 and H2:** Include the product name (**BizCircle**) and the role or task keyword in the first few words of the heading.
- **Front-load keywords:** Place the entity name and the task or role keyword at the start of each heading, not at the end.
- **One H1 per section:** Use a single H1 for each major section, with a clear, keyword-rich title.
- **Descriptive H3:** Phrase each H3 as a specific, long-tail keyword phrase (for example, "How to set comment permissions on a BizCircle post").
- **Consistent terminology:** Use the same term for the same concept throughout (for example, always "Business Page," never "company page" or "brand page").
- **Internal linking:** Link related topics with descriptive anchor text that states the destination topic, not "click here."
- **Scannable structure:** Keep headings under about 70 characters where possible, and avoid keyword stuffing.

### AEO rules (answer engine optimization)

- **Question-based H1 and H2:** Phrase H1 and H2 headings as the natural-language questions that people type into search engines and AI assistants (for example, "How do I sign in to BizCircle?" and "What is a BizCircle Member?").
- **Answer-first paragraphs:** Open every H2 and H3 topic with a one- to two-sentence direct answer before the procedure or list, so that answer engines can extract it as a featured snippet.
- **Self-contained answers:** Each answer-first paragraph must make sense without the surrounding text.
- **FAQ formatting:** Phrase each FAQ as a full question that includes the entity name and the role where relevant, and begin each answer with a direct yes, no, or conditional statement.
- **Lists for enumerations:** Use bulleted or numbered lists for steps, limits, and options, because answer engines extract list content well.
- **Explicit conditions:** State conditions plainly (for example, "Only if the recipient has **Accept proposals from anyone** turned on") so that the answer is complete.

### GEO rules (generative engine optimization)

- **Entity clarity:** Name BizCircle and the role in every topic so that generative engines can attribute the content correctly.
- **Claim support:** Attach a PRD reference to factual claims about limits, permissions, and scope, so that generative engines can cite the guide with confidence.
- **Quotable sentences:** Write one or two standalone, quotable sentences per topic that summarize the rule or outcome without pronouns that point outside the sentence.
- **Defined terms on first use:** Define each role and each key term (Business Page, Page Admin, Collaboration Space, Confidential file) the first time it appears in each major section.
- **Structured comparisons:** Where the PRD defines a decision table (for example, who can comment under each setting), present it as a table so that generative engines can extract the relationship.
- **No ambiguous pronouns:** Replace "it," "this," and "they" with the named entity where the referent could be unclear.
- **Consistent facts:** Repeat the same limit or rule identically everywhere it appears, so that generative engines do not see conflicting statements.

## Formatting requirements

- Output must be a downloadable **PDF**.
- Use numbered steps for procedures.
- Use bullet points for lists.
- Include a Table of Contents with hyperlinks.
- Include cross-references (hyperlinks) between related topics.
- Use tables where the PRD defines a relationship among roles, settings, or permissions.

## Procedure-writing rules

- **Anchored context sentence:** Every procedure must begin with one or two sentences that explain:
  - What the procedure is for.
  - Why or when the user performs it.
  - What the result or consequence is.
- **Contextual steps:** Each numbered step must state the action and its object or effect, not just the UI control. For example, write "Select **Save** to publish the changes to the Business Page," not "Select Save."
- **Step length:** Keep steps concise but complete. A step may span one sentence with a subordinate clause when the clause adds necessary context.
- **Cross-references in steps:** When a step depends on another topic, link to it inline (for example, "For details, see [How to set comment permissions on a BizCircle post](#how-to-set-comment-permissions-on-a-bizcircle-post)").
- **No unsupported steps:** Do not add a step that the PRD does not support. Mark unclear sequences as "[Information Required from SME: Confirm step sequence]."

## Document structure

### Section 1: What Is BizCircle? Overview, Objectives, Audience, Roles, Features, and Functions

Create a standalone introductory page with the following H2 subsections:

- **What is BizCircle?** A high-level summary.
- **What are the objectives of BizCircle?** The business goals and purpose.
- **Who is BizCircle for?** The target user base.
- **What roles exist in BizCircle?** The distinct user roles: Member, Business Page, Page Admin/Editor, and Platform Admin/Moderator.
- **What features does BizCircle offer?** Categorize the features by audience so the list does not read as one long inventory:
  - **What features do BizCircle Members and Page Admins share?**
  - **What features are unique to BizCircle Members?**
  - **What features are unique to BizCircle Page Admins?**
  - **What features are unique to BizCircle Platform Admins and Moderators?**
- **What functions does BizCircle support?** Categorize the functions using the same four groups as the features section.

### Section 2: BizCircle Quick Start Guide: How to Sign In, Navigate, and Set Up Your Profile

Create a common workflow section applicable to *all* roles. Include H3 topics such as:

- How do I sign in to BizCircle?
- How do I navigate the BizCircle interface?
- How do I update my BizCircle profile?
- How do I set notification preferences in BizCircle?

### Section 3: BizCircle Member Guide: Features, Tasks, and FAQs for Business Owners

- **What is a BizCircle Member?** A brief role description.
- **What can a BizCircle Member do?** The specific capabilities available to this role based on the PRD.
- **Task topics:** Create a separate H3 **How to…** topic for each functionality. Each topic must include an anchored context sentence, numbered steps, and cross-references.
- **BizCircle Member FAQs:** Generate FAQs that address edge cases specific to the Member role (for example, what happens if a post is rejected, how to report content, what happens to comments after a connection is removed).

### Section 4: BizCircle Page Admin Guide: How to Manage Business Pages, Jobs, and Products

- **What is a BizCircle Page Admin?** A brief role description that distinguishes the Business Page entity from the Page Admin person.
- **What can a BizCircle Page Admin do?** The specific capabilities available to this role.
- **Task topics:** Create a separate H3 **How to…** topic for each functionality. Each topic must include an anchored context sentence, numbered steps, and cross-references.
- **BizCircle Page Admin FAQs:** Generate FAQs that address edge cases specific to the Page Admin role (for example, managing member requests, content moderation within the page, what happens when a job post expires).

### Section 5: BizCircle Platform Admin and Moderator Guide: How to Verify Accounts, Manage Users, and Enforce Policies

- **What is a BizCircle Platform Admin or Moderator?** A brief role description.
- **What can a BizCircle Platform Admin or Moderator do?** The specific capabilities available to this role.
- **Task topics:** Create a separate H3 **How to…** topic for each functionality. Each topic must include an anchored context sentence, numbered steps, and cross-references.
- **BizCircle Platform Admin and Moderator FAQs:** Generate FAQs that address edge cases specific to this role (for example, system-wide policy enforcement, user bans, verification appeals, report SLAs).

## Content hierarchy

- Use **H1** for section titles.
- Use **H2** for role names and major topic groups.
- Use **H3** for individual task topics.

## Technical specifications

- **Navigation:** Ensure the PDF has a clickable Table of Contents and internal hyperlinks for easy navigation.
- **Tone:** Professional, instructional, and concise.
- **Output:** Generate the content in Markdown so that it can be directly converted to a PDF, and provide the final downloadable file.

## Output checklist

Before delivering the guide, verify the following:

### Hallucination checks
1 Every feature, limit, permission, and behavior maps to a PRD requirement ID or section.
- No UI label appears that the PRD does not contain, or each assumed label is marked "[Information Required from SME: UI label]."
- No numeric limit appears that the PRD does not state.
- No later-phase or non-goal item appears as available in v1.
- No role performs a task that the PRD assigns to a different role.
- Every FAQ answer rests on a PRD statement or is marked as a gap.

### SEO checks
- Every H1 and H2 includes the entity name (**BizCircle**) or the role name.
- Keywords appear at the start of headings.
- Terminology is consistent across all sections.
- Cross-reference anchor text describes the destination topic.

### AEO checks
- Every H3 task topic starts with **How to…**.
- Every H2 and H3 opens with a self-contained answer-first paragraph.
- Every FAQ question includes the entity name and role where relevant, and every answer opens with a direct yes, no, or conditional statement.
- Conditions and limits are stated explicitly in the answer text.

### GEO checks
- Every topic names BizCircle and the role.
- Factual claims carry a PRD reference.
- Each topic contains at least one standalone, quotable sentence.
- Role and key terms are defined on first use in each major section.
- PRD-defined decision tables appear as tables.
- No ambiguous pronouns remain where the referent could be unclear.
- Repeated limits and rules are worded identically everywhere.

### Structure checks
- Features and functions are split into common and role-specific groups.
- The Table of Contents links resolve to the correct headings.
- All missing data points are marked "[Information Required from SME]."
