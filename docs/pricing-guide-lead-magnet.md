# Pricing guide lead magnet

_Last checked: September 2026. Status: page module ready; form and workflow still to be built in GHL; waiting on the booklet._

A downloadable pricing guide offered in exchange for a name and email. The guide is **emailed**, not downloaded on screen, so the email address we collect is real.

## Approach

Axia already runs a brochure download flow: the form **C5100 Series Download Brochure Form** and the workflow **Form Submitted Free Brochure Download (C5100)**, feeding the **Axia Soft Leads** pipeline. The pricing guide works the same way, so we **clone both and repoint them** instead of building from scratch.

Already in GHL, nothing new needed:
- Tag **`pricing guide`**
- Custom field **Page URL** (see [Quote form page tracking](quote-form-page-tracking.md))
- Pipeline **Axia Soft Leads** (stages: Brochure → Quiz)

Do the steps in order — each depends on the one before.

## 1. Upload the booklet

GHL → **Media Storage** → upload the PDF and copy its public link. Until the real booklet arrives, use any test PDF so the flow can be tested end to end.

## 2. Form

1. **Sites → Forms → Builder** → clone **C5100 Series Download Brochure Form**.
2. Rename it **`Lead Magnet - Pricing Booklet`**.
3. Fields:

| Field | Required | Notes |
|---|---|---|
| Name | yes | |
| Email | yes | the guide is sent here |
| Page URL | hidden | records which page the download came from |

4. Add the same page-tracking script used on the quote forms.
5. Settings:
   - Button: **Send me the guide**
   - On submit, show a message (not a redirect): _"Thanks! Your pricing guide is on its way. Check your inbox (and spam folder) in the next few minutes."_
   - White background, no border.
   - Same privacy/T&C consent checkbox as the quote forms.

## 3. Pipeline stage

**Opportunities → Pipelines → Axia Soft Leads** → add a stage **`Pricing Guide`** after *Brochure*, so pricing-guide leads stay separate from brochure leads.

## 4. Workflow

1. **Automation → Workflows** → clone **Form Submitted Free Brochure Download (C5100)**.
2. Rename it **`Form Submitted Pricing Guide Download`** and leave it as a **draft** until testing passes.
3. Read what the original does before changing anything, then make the copy do this:

**Trigger:** Form Submitted → form is `Lead Magnet - Pricing Booklet`.

**Actions:**
1. Add tag `pricing guide`.
2. Create/update opportunity — *Axia Soft Leads › Pricing Guide*, name `{{contact.name}} - Pricing guide`, source `Pricing booklet`, **no duplicates** (repeat downloads don't create a second opportunity).
3. Delivery email — subject _"Your Axia Office pricing guide"_:
   > Hi {{contact.first_name}},
   >
   > Thanks for requesting our photocopier pricing guide. You can download it here: **[Download the pricing guide]**
   >
   > If you'd like prices for your office specifically, just reply to this email or call us on (02) 9975 0888. We'll review what you have now and quote the same day.
   >
   > The Axia Office team
4. Internal notification to sales: _"New pricing guide download: {{contact.name}}, {{contact.company_name}}, {{contact.phone}}. From page: {{contact.page_url}}"_
5. Nurture — keep whatever nurture hand-off the brochure workflow already has, once confirmed as the right sequence.

## 5. Putting it on a page

The same form works in two layouts; both are ready.

- **Inline card** — sits in the page like a normal section. Cover image can go left or right.
- **Popup** — hidden until opened. Opens from any button or link pointing to `#pricing-guide`, or from a link like `https://axiaoffice.com.au/some-page#pricing-guide`. Can optionally open after a set time or when the visitor goes to leave (both off by default, and limited to once a week).

To use either: get the form's embed code (form → **Integrate → Embed**), place it in the module's form slot, and paste the module into a Custom HTML element. Both can be used on the same page.

GHL's own popup option also works, but can't be styled to match the site or opened from any button.

## 6. Test before going live

- [ ] Submit on a test page with your own email.
- [ ] Delivery email arrives and the link opens the PDF.
- [ ] Contact has the `pricing guide` tag.
- [ ] **Page URL** shows the test page, not the form's own address.
- [ ] Opportunity created in *Axia Soft Leads › Pricing Guide*.
- [ ] Internal notification received.
- [ ] The original C5100 brochure flow still works.
- [ ] Second submission with the same email: no duplicate opportunity.
- [ ] Popup opens from its button and closes with X, Esc or clicking outside.
- [ ] Checked on a phone: cover on top, form full width.

## Still needed

1. The booklet PDF.
2. Which blog post it goes on first (the top-ranking small-business leasing post).
3. Confirmation of which nurture email sequence it should feed.
4. The booklet's contents, so the module's three bullet points match.
