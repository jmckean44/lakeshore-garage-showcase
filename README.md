# Lakeshore Garage: a broken WordPress site replaced

A new mobile-first site for Lakeshore Garage, a family-run auto repair shop in business since 1975 and in Toronto's Junction since 1980.

**Live:** [lakeshoregarage.ca](https://lakeshoregarage.ca)
**Source:** private client code, available on request. [Get in touch](https://jmckean.ca/#contact) and I'll give you read access.

![Lakeshore Garage homepage](screenshots/homepage.webp)

## The problem

The old WordPress site showed a PHP error across the top of every page, with no content below the header. Google had even indexed an error message as one of the site's pages. Anyone checking the shop online found nothing to confirm its services or how to book a car in.

## What I built

A custom one-page site, built without WordPress or plugins, designed around the shop's own history and look:

- **A photo carousel of the shop** with an "In business since 1975" badge, a clear list of what they fix, a gallery of recent work and a plain-language "How a repair runs" section.
- **Contact made easy on a phone:** call and text buttons (the shop takes texts), shop hours, a map and directions.
- **A drop-off request form** with spam protection. Every request is emailed to the shop and the customer gets an automatic confirmation.
- **Testimonials and an FAQ** that answer common questions before the call.

![The site on a phone: the homepage and the contact section](screenshots/mobile.webp)

## Technical notes

- A static site with no framework or build step: hand-written HTML, CSS and JavaScript on Netlify, so there is nothing to patch or update.
- Netlify Forms has no Turnstile support, so the drop-off form posts to a Netlify Function first. It checks a honeypot and the Cloudflare Turnstile token, forwards the request to Netlify Forms, then sends the customer's confirmation email through Resend.
- AutoRepair, FAQ and service structured data, so search engines and AI assistants can read the business details, services and answers. Set up in Google Search Console.
- Analytics tracks calls, texts and form requests, and the owners get a monthly email report on visits and leads.

**Stack:** HTML · CSS · JavaScript · Netlify Functions · Netlify Forms · Cloudflare Turnstile · Resend
