# Roshan 2026 Recap — Remotion Prompt Pack for Claude Code

## Copy-paste prompt for Claude Code

```
Build me a premium Instagram year-recap video with Remotion (React). 1080x1920, 30fps, 32-36 seconds, silent (I will add trending audio in Instagram).

REFERENCE: I will give you roshan-recap-2026-v4-ui.mp4 — that is the rough version. I want the same story, 100x more premium, like a tech app launch film on X/Twitter (Linear / Raycast / Apple keynote style motion design).

STORY / SCENES:
1. (0-3s) Dark background (#0A0A0F) with a soft radial glow. An iPhone frame springs in (spring physics, slight overshoot) showing my Instagram profile UI, pixel-faithful mock: profile photo with gradient ring, @roshan_raghuwanshi_, "Roshan | Marketing Strategist", 7,651 followers, bio "Marketing Strategist | AI + Public Audits", Follow/Message buttons, highlights row, 3-column grid of my Reel thumbnails.
2. (3-20s) One by one, a Reel card lifts out of the grid (shared-element transition: scale up + move to center, background phone scales down slightly and blurs — real depth of field). Inside the card, the actual Reel VIDEO plays (muted). Below it, a liquid-glass insights chip (backdrop blur, translucent, glossy top edge) counts up: views, then shares. Card then shrinks back into its grid slot. Next Reel lifts. Reels in order:
   - Ashoka Palm Meadows — 1,90,491 views, 2,957 shares
   - Ramji Halwai — 1,65,682 views
   - The Sendh Lake City — 1,38,456 views, 4,901 shares
   - Raheja Avana — 1,37,739 views, 3,050 shares
   - Giri Zever Mahal — 1,36,239 views, 321 follows
   - Claude Code — 80,000+ views, 1,000+ comments
   - Avinash Foundation (climax, hold longer) — 2,12,379 views, 14,487 shares
3. (20-29s) Phone fades back and blurs. Totals count up one by one, huge elegant numerals with letterspaced labels, floating liquid-glass icon chips (eye, share arrow, comment bubble) drifting with parallax:
   54,24,527 VIEWS → 1,52,203 SHARES → 12,748 COMMENTS → 51 BRANDS
4. (29-34s) Profile card returns to center, calm. Thin elegant "2027", then "AUDIT. HAR JAGAH." letterspaced, then a liquid-glass pill: "DM 'AUDIT' — pehla audit free". Hold 1.5s. End.

MOTION RULES:
- Every movement uses spring() or ease-out cubic. No linear motion, no hard cuts. One motion creates the next (continuous chain).
- Numbers count with Indian digit grouping (54,24,527 not 5,424,527).
- Liquid glass everywhere: backdrop-filter blur feel, 1px bright top edge, soft shadow, rounded 24px corners.
- Typography: Inter or SF-style. Thin elegant for big words, bold for numbers. Gold (#D4AF6A) + cream (#F5EFE6) on near-black.
- Instagram safe zone: no text in top 14% or bottom 35% of frame.
- Subtle film grain + vignette overlay for premium feel.
- 3D tilt on cards following a slow sine (max 4 degrees) for depth.

DELIVER: the Remotion project + rendered MP4 (H.264, CRF 16). Show me a preview frame from each scene before full render.
```

## Files to give Claude (GitHub repo mein daal do)
1. `roshan-recap-2026-v4-ui.mp4` — reference (rough version)
2. Reel clips (segments folder se): Ashoka, Ramji, Sendh, Raheja, Giri, Claude, Avinash — har ek 3-4 second ka best hissa
3. Profile photo: `roshan-photo.jpg`
4. Ye prompt pack file

## Data (verified, kuch invent mat karna)
- Followers: 7,651 | Total views 2026: 54,24,527 | Shares: 1,52,203 | Comments: 12,748 | Brands: 51 | Net followers: +5,464
- Bio: "Marketing Strategist | AI + Public Audits 🤖 / 51 brands • 5.42M views • 18 paise/view / DM 'AUDIT' — pehla audit free"
- Handle: @roshan_raghuwanshi_ | Naam: Roshan | Marketing Strategist

## Quality checklist (Claude ko bolna)
- Preview frames pehle, full render baad mein
- Numbers Indian grouping mein
- Safe zone respect
- Silent render, audio Instagram mein lagega
- 31 Dec shaam posting hai, usse pehle final chahiye
