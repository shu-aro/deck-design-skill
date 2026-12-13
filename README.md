# Deck Design Skill

A Claude Code skill that makes AI agents build decks, one-pagers and reports the way I do.

I took sixteen of my own Figma files (client decks, case-competition decks, proposals, brochures, carousels and an A4 strategy report) and wrote down the rules behind them: how a page makes its argument, the layouts, type, colour, spacing, and what never goes on a slide. An agent that loads the skill follows those rules instead of making generic slides.

The core rule: **a page is an argument, not a container.** Every page carries a title plus a one-line claim, and everything below it is evidence for that claim.

## Install

```sh
git clone https://github.com/shu-aro/deck-design-skill
cp -R deck-design-skill/deck-design-shubhra ~/.claude/skills/
```

Claude Code then loads it on its own whenever you ask for a deck, one-pager, brochure or report.
