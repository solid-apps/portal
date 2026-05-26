# portal

A **curated, categorized link directory** for your [Solid](https://solidproject.org)
pod — Yahoo/DMOZ style. Organize links into named categories (Tech, News, Tools…),
each with a title and description; it renders as a clean **start page** that's
**public-readable**, so it doubles as a directory others can visit.

One self-contained HTML file, no build, no external libraries.

## How it works

- Discovers your pod from your WebID (`pim:storage`), then reads/writes a single
  doc at `<pod>/public/portal/directory.jsonld` (public-read).
- Links use the established **`bookmark:` ontology** (`dc:title`,
  `bookmark:recalls`, `dc:description`), so they interoperate with `bookmarks`.
- **View** shows the directory as category cards; **Edit** (signed in) lets you
  add/rename/remove categories and links and Save.

## Data model

```
<pod>/public/portal/directory.jsonld
{ "@context": {"@vocab":"urn:solid:portal#","schema":"https://schema.org/",
               "bookmark":"http://www.w3.org/2002/01/bookmark#","dc":"http://purl.org/dc/elements/1.1/"},
  "@id":"#this", "@type":"schema:CollectionPage", "schema:name":"My Portal",
  "categories": [
    { "name":"Solid", "links": [
      { "@type":"bookmark:Bookmark", "dc:title":"Solid Project",
        "bookmark:recalls":{"@id":"https://solidproject.org"}, "dc:description":"The web, decentralized" }
    ] }
  ] }
```

## Notes / scope (v1)

- Sign-in required to load/edit (it resolves *your* pod from your WebID). The doc
  is public-read, so a visitor who knows the URL can view it; a public
  "browse anyone's portal by WebID" front door is a natural follow-up.
- New portals start with a couple of example categories so it isn't empty.

## Run

Static — open `index.html`, or install via the **store** to
`/public/apps/portal/`.

AGPL-3.0-only.
