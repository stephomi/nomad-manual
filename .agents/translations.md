# Translation sync

The locales in `docs/i18n/` match the English pages as of the commit that last changed this file.
To see what the next sync has to translate:

```sh
git diff $(git log -1 --format=%H -- .agents/translations.md) -- docs/*.md
```

Last sync: 2026-12-27, all 22 locales, from the diff (17 pages). It also added a few late English
edits that the previous sync had missed: finish the English text before starting the locales, and
compare the pages again if it changes during the sync.

Last full retranslation: 2026-11-19. UI labels follow the app's own translations
(`.agents/labels.py`), and each locale has its theme strings in
`docs/.vitepress/locales/<locale>.json`.

Choices to keep in later syncs:
- Address form follows the app's help texts: formal in de, cs, ru, tr, id, zh (您), ja (です/ます);
  informal elsewhere (tu, tú, du, je, ty...).
- `pt` is Brazilian Portuguese, like the app.
- Labels the app doesn't translate (`Overall Subdivision`, `Log events`, `Head`, `(All)`...) are
  translated naturally or built from translated parts; product and algorithm names stay English.
- Where the app's string is stale or wrong (the bottom bar / floating windows headings still say
  "Add shortcuts...", `history.replay.reverse` in ko/zh), the page uses plain wording instead.
