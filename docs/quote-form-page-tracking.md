# Quote form page tracking

_Last checked: September 2026_

## Why it matters

Every quote lead should show **which page the visitor was on** when they asked for a quote — a Canon model page, the leasing page, a blog post. That tells us which pages actually produce leads.

## How it works

- Every quote form carries a hidden **Page URL** field (`contact.page_url`). The visitor never sees it.
- A small script on the form fills that field with the address of the page the form sits on.
- The answer is saved on the contact record in GHL, under **Page URL**.

All 7 main lead-capture funnels were confirmed in September 2026 to have both the field and the script live.

## The header "Quick Quote" button

The Quick Quote button in the site header takes the visitor to `/request-quote`. On its own, that would record `/request-quote` as the page — losing where they actually were. The fix has two parts:

1. **In the global header (Universal Section):** a script adds the visitor's current page to the Quick Quote link as `?src=...` when they click it.
2. **On `/request-quote`:** the form's script reads `?src=` first, and only falls back to its own address if there isn't one.

### Rollout checklist

- [ ] Header script pasted into the Universal Section's custom code.
- [ ] `/request-quote` page-tracking script replaced with the version that reads `?src=`.
- [ ] Test: open any page (e.g. `/canon`), click **Quick Quote**, check the address bar shows `?src=...`, submit a test, and confirm the contact's **Page URL** shows the original page.
- [ ] Repeat the script swap on every other page that carries the standard quote form.

## Rules

- **One standard quote form sitewide.** The aim is that every page uses the same survey form with the Page URL field, rather than one-off forms and quizzes.
- Any new form that captures leads should include the hidden Page URL field and the script.
- Swap forms at weekends, when no paid ads are running, and check on mobile afterwards.
