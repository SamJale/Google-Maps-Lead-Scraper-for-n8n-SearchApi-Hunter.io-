# Scrape Google Maps Business Leads to Google Sheets with SearchApi

Turn a list of business categories and locations into a clean, deduplicated lead list (business name, phone, website, address, rating, review count, and optionally an email) pulled live from Google Maps through [SearchApi.io](https://www.searchapi.io/) and enriched with [Hunter.io](https://hunter.io/). No scraping infrastructure, no proxies, no manual copy-paste.

## Who's it for

- Agencies and freelancers building local prospecting lists for cold outreach
- Sales and lead-gen teams that need contact details for businesses in a category and area
- Founders doing local market research (who's around, how they rate, do they have a site)

## What it does

You give it categories (e.g. `dentist, orthodontist`) and locations (e.g. `Austin, Texas; Denver, Colorado`). It runs a live Google Maps search for every category-and-location combination, pages through the results for depth, removes duplicate businesses, looks up an email for each one via Hunter.io, and appends each lead as a row in your Google Sheet.

## How it works

1. **Run Now / Schedule Weekly** lets you trigger it on demand, or activate the workflow to pull fresh listings every Monday at 08:00.
2. **Settings** is the only node you edit. It holds your `categories` and `locations`.
3. **Build Search Queries** expands your lists into one Google Maps search per category × location × page. Google Maps has no separate "location" parameter, so the location is folded into the query itself (`"coffee shop in Austin, Texas"`), which is how Maps expects it.
4. **Scrape Google Maps** calls SearchApi.io's Google Maps engine once per search, with automatic retries.
5. **Extract Leads** flattens the `local_results` from every page into one row per business, removes duplicates (by Google `place_id`), and derives each business's domain from its website.
6. **Find Emails (Hunter)** runs a Hunter.io Domain Search for each business domain. **Attach Emails** then merges the highest-confidence email back onto the lead. Businesses with no website (and so no domain) pass straight through with a blank email. Don't need emails? Delete these two nodes.
7. **Save Leads to Sheet** appends each lead to your Google Sheet.

## What lands in your sheet

| business | category | location | type | address | phone | website | email | rating | reviews | maps_url | place_id |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Jo's Coffee South Congress | coffee shop | Austin, Texas, United States | Coffee shop | 1300 S Congress Ave, Austin, TX 78704 | (512) 852-2300 | https://www.joscoffee.com/south-congress-jos | hello@joscoffee.com | 4.4 | 1974 | https://www.google.com/maps/place/?q=place_id:ChIJ1S_Bov20RIYRe7MiR8tYawY | ChIJ1S_Bov20RIYRe7MiR8tYawY |
| Plant Magic Cafe | cafe | Denver, Colorado, United States | Coffee shop | 925 E 17th Ave, Denver, CO 80218 | (720) 432-4211 | https://plantmagiccafe.com/ | | 4.8 | 245 | https://www.google.com/maps/place/?q=place_id:… | … |

A single test run of two categories across two cities returned **118 unique businesses**, with addresses on 100% of rows, websites on ~96%, and phone numbers on ~68% (some businesses simply don't list a phone on Maps). Emails are added for the domains Hunter has on file, and coverage varies by business and by your Hunter plan.

## Setup (about 3 minutes)

1. **Install the SearchApi community node**: Settings → Community Nodes → install `@searchapi/n8n-nodes-searchapi`.
2. **Add your SearchApi key**: create a SearchApi credential and select it on the **Scrape Google Maps** node. Get a key at [searchapi.io](https://www.searchapi.io/) (free trial to start).
3. **Add your Hunter.io key**: create a Hunter credential and select it on the **Find Emails (Hunter)** node. Get a key at [hunter.io](https://hunter.io/). Not doing email enrichment? Delete the **Find Emails (Hunter)** and **Attach Emails** nodes and reconnect **Extract Leads → Save Leads to Sheet**.
4. **Create a Google Sheet** with a header row containing exactly these columns:
   `business, category, location, type, address, phone, website, email, rating, reviews, maps_url, place_id`
5. **Connect Google Sheets** on the **Save Leads to Sheet** node and pick your spreadsheet and tab.
6. **Edit the Settings node**:
   - `categories` is comma-separated business types, e.g. `dentist, orthodontist`
   - `locations` is **semicolon-separated** places, e.g. `Austin, Texas; Denver, Colorado` (semicolons, because location names contain commas)
7. **Run it** with **Run Now**, or activate the workflow to run on the weekly schedule.

## Good to know

- **Location goes in the query, not a separate field.** The Google Maps engine targets a place by reading it from the search text, so `"coffee shop in Austin, Texas"` is exactly right. Keep locations specific (city plus state or country) for accurate results.
- **Depth is controlled by pages.** Each page returns up to ~20 businesses. The template fetches 2 pages per category-and-location (~40 leads each). Raise `PAGES` in **Build Search Queries** for more.
- **Duplicates are removed within a run** by `place_id`. If you run repeatedly into the same sheet, see "Make it yours" below to avoid duplicates across runs.
- **Missing phones and emails are normal.** Not every business lists a phone on Google Maps, and Hunter only has emails for some domains, so those cells are left blank.
- **Email is best-effort.** Hunter returns the emails on file for a domain (often a generic `info@` or `contact@`), and the workflow keeps the highest-confidence one. Verify before cold-emailing, and mind local anti-spam rules (GDPR, CAN-SPAM).
- **Cost scales with searches.** SearchApi usage is categories × locations × pages per run (two categories × two cities × two pages = 8 searches). Hunter usage is **one Domain Search credit per unique lead**, so a 100-lead run spends about 100 Hunter credits. Watch this on larger runs, or drop the Hunter nodes.

## Make it yours

- **Dedupe across runs**: switch the **Save Leads to Sheet** node from *Append* to *Append or Update* and match on the `place_id` column, so re-running never duplicates a business.
- **Filter the list**: add an IF node after **Extract Leads** to keep only leads with a website, a phone, or a minimum rating or review count.
- **Change the destination**: swap Google Sheets for Airtable, a CRM, or an email/Slack digest. **Extract Leads** already outputs clean, structured rows.
- **Verify or personalize emails**: add a Hunter *Email Verifier* step after **Attach Emails**, or pass each row to an LLM to draft a personalized first line from the business name, type, and rating.
- **Precise geo-targeting**: for hyper-local results, the SearchApi Google Maps engine also accepts GPS coordinates (`ll`, e.g. `@40.70,-73.99,12z`) instead of a place name.

## Requirements

- A [SearchApi.io](https://www.searchapi.io/) account and API key (paid, with a free trial)
- The `@searchapi/n8n-nodes-searchapi` community node
- **Google Sheets** (an OAuth connection in n8n) as the destination
- **Hunter.io** account and API key, optional, only if you keep the email-enrichment nodes
- n8n ≥ 1.30

---

*Powered by [SearchApi.io](https://www.searchapi.io/): real-time Google Maps, Search, Images and Shopping data via one API.*
