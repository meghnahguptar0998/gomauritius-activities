# GoMauritius Activities & Local Food

A static discovery-directory MVP for activities, restaurants, street food and wellness across Mauritius.

## Website

https://meghnahguptar0998.github.io/gomauritius-activities/

## Current features

- Homepage displays six broad categories rather than a wall of activity listings.
- Visitors can browse/search the research directory and filter by region.
- Directory includes activity operators, nature/adventure attractions, restaurants, market/street-food area leads, food tours and massage/spa/wellness organizations.
- Booking enquiry prototype prepares a message and links the visitor to the provider's public page.
- Safety, licensing and permission notes plus self-guided public/ticketed route ideas.

## Booking and revenue: important limitations

This is still a static GitHub Pages website. The enquiry form does not send or store customer details, confirm availability, make reservations, charge a card, issue refunds or track commissions. It copies/prepares text for visitors to contact providers themselves. No commission partnership is active.

Before accepting bookings or payment:

1. Contact the Mauritius Tourism Authority to confirm which licence category applies to your exact marketplace/agency activity. Check official guidance: https://www.tourismauthority.mu/tourist-enterprise-licence/guidelines-and-policies/ and https://elicensing.govmu.org/.
2. Get written provider agreements defining the lead/booking attribution, commission, refund/cancellation treatment, customer support, settlement and data roles.
3. Obtain business-specific payment-processing, tax and privacy advice; ask a Mauritian acquirer such as MCB for merchant onboarding and written fees. Do not assume a payment gateway or Juice wallet lets a static site split payments or collect commission.
4. Add a secure backend/database, provider availability handling, payment gateway, privacy notice, terms, cancellation/refund process and admin tools. Never collect card details in a static HTML form.

Suggested negotiation starting points (not legal or market-established rates, not live offers): 10% of completed activity bookings; consider 12–15% only where added marketing/support justifies it; 5–8% restaurant referral or a fixed fee per redeemed reservation. Contract rates and customer-facing disclosure must be agreed before use. Exclude refunded/cancelled orders from commission and reconcile against provider records.

## Listing accuracy and safety

All providers are research leads, not endorsements, partners or verified safe/licensed operators. Public websites/directories do not prove current Mauritius business registration, applicable licence, insurance, access permission or safety performance. Contact organizations, confirm current contact/location/services and verify documentation before publishing as verified. Restaurant opening hours/menus change. Street-food area entries are map-search leads; vendors may change.

Do not guide paying visitors or sell guided tours until applicable Tourism Authority requirements, land/site-owner permission, insurance, safety processes and activity-specific qualifications are confirmed. Never direct visitors onto private/protected land or unverified off-trail routes.

## Images and edits

The page uses varied remote Unsplash image URLs and Google Fonts; internet access is required. Images are illustrative and are not photos of the individual listed providers. For commercial launch, review image licensing/attribution and replace with your own authorized provider photographs where possible. No AI-generated image assets are included in this update.

Edit `index.html` in GitHub or locally. A commit to `main` republishes through GitHub Pages. Local preview: `python3 -m http.server 8080` then open `http://localhost:8080`.
