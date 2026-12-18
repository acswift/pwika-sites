
<!-- vim: set foldmethod=marker fmr=###,--- :-->

![Pwika: SVG-based websites built in Adobe Illustrator][logo]

[logo]: images/github_banner.png "Pwika: SVG-based websites built in Adobe Illustrator"

### Default Pwika Sites

Every new Pwika site starts as a copy of one of these two sites, working demos with pages on animation, fonts, video and more:

- English: [en.pwika.com](https://en.pwika.com)
- French: [fr.pwika.com](https://fr.pwika.com)

Each folder holds a complete site, just as the user sees it on their computer: the Illustrator files for the pages and modules, the fonts, images and templates, and a JSON export of the site's database.

[pwika-admin](https://github.com/acswift/pwika-admin) creates a client's site from these folders: it copies `SYNC` into the new site and loads the JSON. The client then syncs the folder to their computer with [Pwika Sync](https://github.com/acswift/pwika-sync) (Mac) or WinSCP (PC) and goes on from there in Illustrator.

---
### What's Inside

```text
en-source/SYNC/               the English site (fr-source is the same, in French)
├── Home.ai, Page 2.ai, …     one Illustrator file per page
├── Menu Module.ai, …         parts shared between pages
├── New Page.ait, …           templates for new pages and modules
├── Links/                    images placed in the Illustrator files
├── SYSTEM/                   fonts, images, styles and templates used by the site
└── 260112-2.3.5.json         the database: yymmdd, then the django-svija version
```

The folder names inside `SYNC` are the ones the Illustrator panel, Pwika Sync and the server expect, so they keep their spaces and capitals.

The JSON holds the site's content and settings, but no user accounts, sessions or admin history: pwika-admin creates the client's account itself.

---
### License

Copyright (c) Andrew Swift — [CC BY 4.0](LICENSE): the Illustrator files, images and site content can be reused with credit.

The fonts in `SYSTEM/Fonts/` keep their own licenses, which are in `SYSTEM/Fonts/Licenses/`.
