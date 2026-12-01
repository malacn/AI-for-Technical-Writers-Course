# Create a BizCircle Post & Control Who Can Comment

*Choose who sees each post and who can comment — audience and comment permission are separate settings.*

**Quick answer:** Every BizCircle post has **two independent settings**: **audience** (Public or Connections only) and **comment permission** (Connections only or Anyone). The default for new members is **Connections only** for both. Comment permission is enforced **on the server**, not just in the UI. Changing from "Anyone" to "Connections only" after publishing blocks new non-connection comments but does **not** delete existing ones.

The two settings are independent on purpose: you can publish to the public but restrict comments to connections, or publish to connections only and still let any verified member who somehow sees the post comment. Most confusion comes from treating them as one control, so the permission matrix below is the part worth bookmarking.

## Who can create posts on BizCircle?

Verified members and Page Admins can create posts, either from a personal profile or from a Business Page they administer. Pending accounts cannot post. This guide applies to BizCircle v1.0+ on web, iOS, and Android.

## What you need before posting on BizCircle

- A **Verified** BizCircle account.
- Optional: change your default audience in **Settings → Posting defaults**.
- Optional: alt text ready for images (P1 accessibility feature).

## How to create a post on BizCircle

1. Select **Start a post** at the top of the feed.
2. Add content: text (up to **3,000 characters**), hashtags, @mentions, up to **9 images**, video up to **10 minutes**, GIFs, PDF documents, links, or a poll.
3. Choose **Audience**: Public or Connections only.
4. Choose **Comment setting**:
   - **Connections only** (default) — only 1st-degree connections can comment.
   - **Anyone** — any verified member who can see the post can comment.
5. Select **Post**.

> **Tip:** Add alt text to images for accessibility (P1). Video auto-captions are applied where possible.

## Who can comment on a BizCircle post?

| Commenter's relationship to author | Setting: Connections only | Setting: Anyone | Can view comments? |
|---|---|---|---|
| Connected (1st degree) | Can comment | Can comment | Yes |
| Follower, not connected | Cannot comment | Can comment | Yes |
| Other verified member | Cannot comment | Can comment | Yes (if Public) |
| Blocked member | Cannot comment | Cannot comment | No |
| Pending/unverified | Cannot comment | Cannot comment | Limited |

If an ineligible user tries to comment, they see: *"Only connections can comment on this post. Send a connection request."*

## How to edit a post or change comment permissions

1. Open your post → **More** (⋯).
2. Choose **Edit** (within 24 hours; an "Edited" tag is shown), **Delete**, or **Pin**.
3. To change comment permission after publishing, select **Edit comment settings**.
   - Changing from **Anyone** to **Connections only** does **not** delete existing comments; it blocks new comments from non-connections.

## BizCircle post and comment edge cases

- **Connection removed:** Earlier comments from the former connection remain, but they can no longer add new comments on "Connections only" posts.
- **Author deletes a comment:** Post authors can delete any comment on their post and can block a commenter from their posts.

## Troubleshooting BizCircle posts and comments

| Problem | Solution |
|---|---|
| Can't comment on a post | You may be a follower, not a connection. Send a connection request, or ask the author to change the setting to "Anyone." |
| Comment button greyed out | The author may have turned comments off (P1) or you are blocked. |
| "Edited" tag missing | Edits are only allowed within 24 hours of posting. |
| Post not visible to connections | Check the audience setting; "Connections only" hides the post from followers and the public. |

## BizCircle post and comment FAQs

<details>
<summary>What is the default comment setting on BizCircle posts?</summary>

The default is **Connections only** — only your 1st-degree connections can comment. New members also default to a **Connections only** audience, so a first post is visible only to people you have already accepted as connections. Both defaults can be changed in **Settings → Posting defaults** or per post.
</details>

<details>
<summary>Does changing comment settings delete existing comments?</summary>

No. Switching from "Anyone" to "Connections only" preserves existing comments but blocks new comments from non-connections. This is deliberate: the change is a forward-looking filter, not a retroactive deletion. If you want to remove specific existing comments, delete them individually from the post menu.
</details>

<details>
<summary>Can followers comment on my BizCircle posts?</summary>

Only if you set the post's comment permission to "Anyone." Otherwise, followers can view but not comment. Followers are a useful audience for reach without relationship commitment, but the default "Connections only" setting keeps the comment thread high-signal. If you want public discussion, switch the individual post to "Anyone."
</details>

<details>
<summary>What happens to comments if I remove a BizCircle connection?</summary>

Earlier comments remain visible, but the former connection can no longer add new comments on "Connections only" posts. This preserves conversation continuity while removing the commenter's ongoing access. On "Anyone" posts, the former connection can still comment because comment eligibility there does not depend on connection status.
</details>

<details>
<summary>How long do I have to edit a BizCircle post?</summary>

You can edit within **24 hours** of posting, and an "Edited" tag is displayed after changes. The window exists to keep the feed honest — readers can trust that older posts are in their original form — while still allowing quick corrections of typos, broken links, or misstated facts.
</details>

## Related BizCircle posting articles

- [Connect with other members and manage connection requests](connect-manage-connection-requests.md)
- [Report content and manage your safety](report-content-safety.md)
- [Use messaging and manage message requests](messaging-message-requests.md)
