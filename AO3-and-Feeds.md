# AO3 & Feeds

Nectar is designed around **archival reading** of AO3 works and [Ambrosia](https://github.com/kyrielie/ambrosia) libraries.

## Subscribing to AO3 Searches & Works

1. Filter works on AO3 in Safari (by fandom, tags, completion status, sort order, etc.) and copy the URL.
2. Open Nectar and use **Add** (**Smart Add**):
   - Paste an **AO3 search/tag/author/series URL** to subscribe to it as a **Shelf** (feed).
   - Paste one or more **AO3 work URLs** (or a list of open tabs) to import them directly.
3. **Pagination:** For AO3 search feeds, you can load additional pages ("Load more" or fetch a specific page number) from the shelf or **Shelf Inspector**.

> **Polite fetching:** Routine shelf refreshes only fetch lightweight metadata stubs — Nectar never bulk-scrapes AO3 work bodies in the background. Full chapter text is fetched on demand when you open a work.

## AO3 Account (Optional)

You do **not** need to log in to AO3 to use Nectar. If you choose to log in (for restricted works or kudos):

- Go to **Settings → AO3 Account**.
- Nectar signs you in through an in-app Safari session; your credentials stay on your device.
- **Kudos on Love:** When enabled, marking a work as **Loved** can also leave kudos on AO3.

## Works Needing Attention

If a work fails to fetch, hits a regression guard (e.g., a truncated/short response), or is flagged missing on AO3, it appears in **Works Needing Attention**, where you can **Retry Now**, **Review Update**, **Clear Content**, or **Export EPUB**.

## Ambrosia Sync

If you self-host an [Ambrosia](https://github.com/kyrielie/ambrosia) library, Nectar reads its `_ambrosia` JSON Feed extension (word count, chapters, fandom, rating, warnings, series, book identity) and supports paginated SQLite transfer for large collections.

## Book Identity

The same work appearing in multiple shelves or re-imported from Ambrosia shares a single **book identity** (`bookKey`). Read/Loved status and scroll-based reading progress stay in sync across all copies.
