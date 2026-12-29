# viral-mechanics

**Vlad Svitanko's field guide, [How Algorithms Decide What Goes Viral](https://x.com/vladsvitanko/status/2137172933818876190), as a Claude skill.**

Paste a draft tweet. The skill runs it through Vlad's guide:

- his **60-second pre-publish check**: does a stranger get it in two seconds, would someone save or quote it, is it free of cheap bait, does it read clearly outside your bubble
- his **ten mechanics**, naming the ones your draft breaks
- his **three breakout archetypes**: reference, live stance or insider receipt

Then it hands back your post, fixed, in your own voice:

- **New copy**, ready to paste
- **What changed**, each change tagged with the mechanic behind it
- **Why it's more effective**, in the guide's terms

It edits as little as it can and never invents numbers or stories you didn't give it. Where a real detail of yours would turn the post into a receipt, it leaves a `[bracket]` for you to fill.

> Everything the skill checks comes from Vlad's guide, summarised in other words. It's unofficial and not affiliated with him. Read the original.

## Example

Before:

```text
Been thinking a lot about onboarding lately. We ran some experiments and found some interesting stuff about where people drop off. Turns out the "company size" field was costing us 38% of signups, so we deleted it.
```

**60-second check:** 2-second clarity ✗ · save or quote ✗ · no bait ✓ · outside the bubble ✓ → new copy passes all four
**Archetype:** none yet → C, insider receipt

**New copy**

```text
One form field was costing us 38% of signups.

It was "Company size". We deleted it.
```

**What changed**
- 01 First-Hour Gate: the number moved to line 1; the warm-up is gone
- 09 Dark-Social Shares: the field is named, so it's something to check against your own form

**Why it's more effective:** a stranger gets it in two seconds, and it's first-hand proof only you have. A founder pastes it to their PM with "check ours".

## The ten mechanics

From the guide:

1. **First-Hour Gate.** Early velocity decides whether a post leaves your followers.
2. **Signal Hierarchy.** Saves, replies, shares and follows count far more than likes.
3. **Negative Penalty.** Mutes and "not interested" cancel a lot of likes.
4. **Cluster Clarity.** The feed has to know who the post is for.
5. **Cross-Cluster Bridge.** Niche expertise, framed for outsiders.
6. **Dwell-Time Physics.** Readable at a glance, worth minutes.
7. **Bookmark Ratio.** Healthy breakouts are saved by more than 1% of viewers.
8. **Quote-Post Loop.** A specific stance gets quoted; agreement flatlines.
9. **Dark-Social Shares.** The link pasted into a group chat with two words above it.
10. **Format Half-Life.** Copy why a format worked, never how it looks.

Plus the small-account advantage, the three laws (earn the stop, earn the save, respect decay) and the weekly mix: one reference, two or three live stances, one receipt.

## Install

**Claude Code, as a plugin**

```
/plugin marketplace add guchar/viral-mechanics
/plugin install viral-mechanics@viral-mechanics
```

**Claude Code, as a plain skill**

```bash
git clone https://github.com/guchar/viral-mechanics /tmp/viral-mechanics && cp -r /tmp/viral-mechanics/skills/viral-mechanics ~/.claude/skills/
```

**Claude apps (web and desktop)**: download `viral-mechanics.zip` from [Releases](https://github.com/guchar/viral-mechanics/releases), then upload it under Skills in Claude's settings.

## Use

Paste a draft and say "run the viral check", "fix this tweet" or "why did this flop?". It also audits a batch of past posts with the guide's save-rate and outlier numbers, and plans a week of posts with Vlad's archetype mix.

## License

MIT, for this skill's text. The guide is Vlad Svitanko's own work; read it at the link above.
