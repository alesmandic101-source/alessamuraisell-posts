# What we're learning (updated daily)

## How the daily check works
Each day: pull every post's numbers through the Windsor.ai for Social Media connector (connector `instagram`, account `17841422405541422`), using get_data with the fields
`media_id, timestamp, media_type, media_reach, media_views, media_total_like_count, media_total_comments_count, media_saved, media_shares, media_follows, media_profile_visits`
and `date_preset: "last_28dT"` (the Windsor trial only reads the last 30 days; "last_2yearsT" errors. Once posts are older than 28 days, keep their last recorded numbers). Also read the comments (`comment_text, comment_timestamp, media_id`).

Score per post = (likes + 3×comments + 3×saves + 2×shares + 5×follows) ÷ max(reach, 1). Judge a post only once it's at least 48 hours old.
A post is a **standout** when its score is at least 1.5× the median score of the other judged posts, and at least 4 posts have been judged. Before that, there isn't enough data: just record the numbers.

## How learnings are used (Aleš's rule)
- Never repeat or copy a post that did well.
- After a standout, make the next 1 or 2 NEW posts *a bit similar*: same type, a related angle or the same format. Then go back to fresh content.
- Default is always new content, unless the data clearly says otherwise.
- Questions people ask in comments are the best source of new topics. Add them as ideas below.

## Numbers
| Folder | Media id | Published | Reach | Likes | Comments | Saves | Shares | Follows | Score | Standout |
|---|---|---|---|---|---|---|---|---|---|---|
| 01-intro | 18101627624208574 | 2026-11-18 | 18 | 0 | 0 | 0 | 1 | 0 | 0.11 | no (all others score 0, rule not meaningful yet) |
| 07-reel-stop-guessing | 18111007739241804 | 2026-11-19 | 15 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 03-how-an-audit-works | 17928707355199440 | 2026-11-21 | 6 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 02-comments-waitlist | 18143348698615567 | 2026-11-22 | 9 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 09-reel-worth-building | 17888184492527208 | 2026-11-29 | 25 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 10-reel-position-beats-power | 18130079230904993 | 2026-12-06 | 26 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 11-reel-what-you-do | 18121616057046233 | 2026-12-13 | 10 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 12-reel-follower-myth | 18137789134755585 | 2026-12-20 | 12 | 0 | 0 | 0 | 0 | 0 | 0.00 | no |
| 13-reel-build-in-public | 18117343010199868 | 2026-12-27 | 4 | 0 | 0 | 0 | 0 | 0 | – | not judged yet (<48h) |

## Learnings (max 10 bullets, newest first, keep only what still holds)
- 8 posts judged; Reel 13 (27 Dec) too new to judge, reach 4 after one day (28 Dec check, no comments). Reel 11 reach 10, Reel 12 at 12; Reels 09/10 at 25/26 (posts before 30 Nov are past Windsor's 28-day window, last numbers kept). Still no standouts: every post except the intro scores 0, so the 1.5×-median rule can't separate anything yet. Only call a standout once the median of the others is above 0.
- Posting continues via the weekly planner's fallback (one post per week, Sundays: Reels 09–13 on 29 Nov–27 Dec); no "Instagram post — …" tasks get created, so the second weekly post is skipped.
- Reels keep reaching more people than carousels: Reels 07/09/10 sit at 15–26 reach, carousels 03 and 02 at 6 and 9. Consistent, but numbers are too small to call a format winner, so keep the 1 Reel + 1 carousel weekly mix. Still no likes, saves or comments on any post (23 Dec).
- Account is brand new: highest reach is 26, no likes, comments or follows from any post yet. Don't read anything into single-digit differences.

## Lean the next 1–2 new posts toward
- Nothing yet: keep rotating content types per BRAND.md.

## Topic ideas from comments and DMs
- (empty)
