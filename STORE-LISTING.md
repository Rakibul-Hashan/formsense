# FormSense — Chrome Web Store submission kit

## Basic info
- **Name:** FormSense — Smart Dummy Form Filler
- **Summary (≤132 chars):** Fill test forms with realistic, context-aware dummy data. Detects US, UK or Bangladesh formats automatically.
- **Category:** Developer Tools
- **Language:** English

## Description
FormSense fills web forms with realistic, consistent dummy data, so you can test sign-up, checkout and contact forms in one click instead of typing the same details again and again.

Most form fillers push random text into every field. FormSense reads each field like a person would: its label, placeholder, name, autocomplete hint, input type, pattern and max length. Then it picks a value that fits.

WHAT MAKES IT DIFFERENT
• Detects the right format automatically: United States, United Kingdom or Bangladesh, from the page language, labels, currency, phone hints, a selected country or your time zone. No settings to pick.
• One consistent identity per fill: the name, email, username, address, city, state or division and postal code all belong together.
• Phone numbers in the correct local format, and they follow placeholder masks like (555) 555-5555 or 01XXXXXXXXX.
• Bangla labels get Bangla names and addresses.
• Respects pattern, maxlength, minlength, min, max and step, so forms pass validation on the first try.
• Smart choices for dropdowns, radio buttons and checkboxes: it matches country, state, gender and title, ticks "I agree" boxes and leaves newsletter boxes alone.
• Matching password and confirm-password, matching email and confirm-email.
• Works with React, Vue and Angular forms and with open shadow DOM.
• Skips hidden honeypot fields, search boxes, captchas and one-time codes.
• Undo restores the page exactly as it was. "New identity" refills with a different person.

HOW TO USE
Click the toolbar icon and press "Fill this page", press Alt+Shift+F, or right-click a field and choose "Fill this form" or "Fill this field only".

SAFE TEST DATA
Emails use the reserved example.com/.net/.org domains. US phone numbers use the 555-01XX range reserved for fiction, UK mobiles use Ofcom's 07700 900XXX drama range, and card fields get public test card numbers that cannot be charged.

FREE, BY AN INDEPENDENT DEVELOPER
FormSense is free and made by Rakibul Hashan Rabbi. If it saves you time, you can support it here:
• Buy Me a Coffee: https://www.buymeacoffee.com/rakibulhashanrabbi
• Website: https://rakibulhashanrabbi.com/
• LinkedIn: https://www.linkedin.com/in/rakibulhashanrabbi/
• Facebook: https://www.facebook.com/rakibulhashanrabbi/

PRIVACY
FormSense runs only when you click it. It has no access to your sites in the background, sends nothing over the network and collects no data.

## Store fields (Store listing / Account tabs)
- **Official URL / Homepage URL:** https://rakibulhashanrabbi.com/ (also set as `homepage_url` in manifest.json)
- **Support URL:** https://rakibulhashanrabbi.com/ (or a contact page on the site)

## Single purpose
Fill form fields on the current page with realistic dummy data for testing.

## Permission justifications
- **activeTab:** Lets FormSense read and fill the form on the current tab only after the user clicks the toolbar button, uses the keyboard shortcut or picks the context-menu item. No access to any site otherwise.
- **scripting:** Injects the bundled fill script into the current tab at that moment, so the form can be filled. No remote code is used.
- **storage:** Saves the user's four on/off settings (overwrite, passwords, agree boxes, highlight) and the last generated identity for the session so it can be copied from the popup.
- **contextMenus:** Adds "Fill this form", "Fill this field only" and "Fill all fields on this page" to the right-click menu.
- **Host permissions:** None requested.
- **Remote code:** No. All JavaScript, fonts and icons are packaged in the extension.

## Data usage (Privacy practices tab)
- Collects none of the listed data types.
- Certify: not sold to third parties; not used for unrelated purposes; not used for creditworthiness or lending.
- Privacy policy URL: host PRIVACY.md (e.g. GitHub Pages or your site) and paste the link.

## Assets in this folder
- icon128.png (128×128, 96×96 artwork with transparent padding)
- screenshot-1-us.png, screenshot-2-bd.png, screenshot-3-uk.png (1280×800)
- promo-small-440x280.png (small promo tile), promo-marquee-1400x560.png (marquee)
