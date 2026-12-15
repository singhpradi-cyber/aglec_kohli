# AGLEC Website — GitHub Pages Ready

This folder is intentionally flat: upload every file directly to the root of your GitHub repository.

## Publish on GitHub Pages
1. Open the GitHub repository `singhpradi-cyber/aglec_kohli`.
2. Upload every file from this folder to the repository root.
3. Go to Settings → Pages.
4. Choose **Deploy from a branch**.
5. Select `main` and `/ (root)`.
6. Save.

Primary Book Appointment actions call **+91 9927005959**, matching the primary number supplied for the Google Business Profile.
WhatsApp: **+91 9927005959**.
Alternate phone: **+91 9762772430**.

Doctor display name: **Dr. Krishna Kohli**.
UPMCI Registration No.: **131386**.

## Consultation routes

- Homepage: general gastroenterology and the existing `#services`, `#liver`, `#endoscopy`, `#doctor` and `#contact` ad destinations.
- `digestive-care-agra.html`: stomach, gut, intestinal, pancreas, gallbladder and appendix consultation information, including IBS and IBD.
- `liver-specialist-agra.html`: liver consultation, fatty liver, hepatitis and chronic liver report review.
- `fibroscan-agra.html`: liver stiffness assessment, preparation, scan booking enquiries and report review. Reception confirms the slot and fee.
- `endoscopy-agra.html`: endoscopy, colonoscopy, sigmoidoscopy, balloon-assisted enteroscopy and ERCP information and preparation enquiries.
- `contact.html`: appointment request, consultation hours and directions.

Hours confirmed by the clinic owner: Dr. Kohli’s OPD is open Monday–Saturday, 10 AM–8 PM IST; Sunday closed. IPD is available 24 hours every day, including Sunday. Structured data separates OPD and IPD departments so inpatient availability is not confused with the doctor’s consultation hours. These are clinic hours, not ad delivery hours.
The original AGLEC logo and approved Dr. Kohli portrait are unchanged. The Maps button targets Dr. Kohli's listing (place ID `ChIJNYV8R8t3dDkRwiCrJwYga7k`).

## Measurement

`script.js` preserves the existing Google Ads tag AW-622603961 and both contact-click actions:

- Telephone click: `WlN6CNiti4wdELnd8KgC`
- WhatsApp click: `TInxCNuti4wdELnd8KgC`

The shared script also configures GA4 `G-BN28KBEX2W` (property 563532182) with explicit, generic `page_view`, `phone_click`, `whatsapp_click` and `directions_click` events. The legacy Ads conversions retain their existing destinations. GA4 events are sent only to GA4; no new Ads conversion IDs are fabricated.

**Before merging/deploying:** disable Enhanced Measurement in the GA4 web stream to prevent automatic outbound URL, search, form and other collection. Verify Google signals and ads personalization are disabled, applicable consent requirements are met, and no patient or health information is transmitted. Generic page titles and origin-only locations intentionally limit page-level reporting. Use Tag Assistant and DebugView after deployment; verify the actual payloads and link only the intended Ads account. Do not create health-based audiences or remarketing.

These events measure contact clicks, not connected calls or confirmed appointments. Google Ads controls whether each action is primary or secondary; this release does not change those settings. Directions are measured in GA4 only and are not counted as legacy Ads contact conversions.

Measurement runs only on the two production domain variants. Preview hosts emit no Ads events. The event configuration uses a generic title and origin-level page/referrer URLs while retaining gclid/gbraid/wbraid. Do not put patient information in URLs or event fields. No enhanced conversions, patient forms or remarketing audiences are added.

## Validation

Run `node --check script.js`, `node --test tests/contact-flow.test.cjs`, and `python tests/check_site.py` (requires beautifulsoup4). Check mobile layouts and menu behavior in the browser before publishing. After a Pages deployment, compare the public HTML and assets with the committed version; a repository commit alone does not prove the public site updated.

## Service landing pages and Ads (25 November 2026)

Gastroenterology, digestive, IBS and IBD ad groups should use `digestive-care-agra.html`; liver groups use `liver-specialist-agra.html`; endoscopy uses `endoscopy-agra.html`; FibroScan uses `fibroscan-agra.html`. Preserve the existing homepage anchors for older links.

The validation workflow runs contact-flow tests and checks links, schema, service destinations and clinic details. On main it also checks the deployed HTML and assets before paid-traffic URLs are updated. A successful commit is not proof of a successful public deployment.

### Tracking still requiring account setup

Legacy contact-click conversion destinations are unchanged. GA4 events must be verified before importing appropriate key events into Ads account 811-327-5686. There is no booking backend, confirmed-appointment event or call-duration measurement in this static site. Do not label contact clicks as patients or bookings. To measure actual outcomes, configure and verify clinic-specific call reporting/conversion actions and connect a booking or reception outcome process. Keep patient names, telephone numbers and clinical details out of analytics events and URLs. Keep existing conversion goals until a replacement has been verified.
