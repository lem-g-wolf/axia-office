# News page: changing the featured article

_Last checked: September 2026_

The top of `/news` (the hero) has two parts:
- **Left:** the headline, intro and quote button.
- **Right:** a featured article card — image, title, category, read time, and a **Read full article →** link.

The whole hero is one Custom Code block in GHL: its styles plus its content.

## Changing the featured article

1. **Start from what's live, not a saved copy.** Copy the current hero code out of GHL (or the live page) first. Saved copies drift — someone edits live and the copy isn't updated — and pasting an old copy overwrites real headline and intro text.
2. **Use the article's real details.** Take the title, image and description from the article page itself. Shorten the title for the card if it's long; don't invent new copy.
3. **Change only the featured card** — image and its alt text, title, category/read time, and the link. Leave the left column alone.
4. **Paste the whole block back** — styles and content together, as one piece, not individual fragments.
5. **Check it with a real click** on the live page: the **Read full article →** link must actually open the article, on desktop and on mobile.

## Rules

- **One link on the card.** The visible **Read full article →** link is the only link. An earlier version also made the whole card clickable with an invisible layer, and that layer silently blocked the visible link. If the whole card should be clickable again, make the card itself the link — never stack a second invisible link over a real one.
- **A link only counts as working once it's been clicked.** Looking at the code isn't enough.
