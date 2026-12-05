# Shell

The frame every page sits in: a sidebar of the pages someone may use, and the page beside it.

- The sidebar names the product, with its mark: the first two characters of its name on the accent square, and its name beside it. That mark and name are the only things that tell the products apart, and they lead to the product's home. The mark keeps its whole size wherever it is, in a phone's row too.
- Pages sit under four headings, the same in every product: Work, Build, Decide and Oversee. A heading with no page this person may use isn't shown. Home, what waits on whoever signed in, is the first page, under Work, and is called Home in every product. Under Build, the things someone builds are listed before the page that starts a new one, which is named for what it makes, such as New agent, so how to build one is never only a button on another page.
- The current page sits on `--accent-soft`, in `--accent`, at 600, with `aria-current="page"`.
- The pages scroll in a column of their own where there are more than the window holds, so the product's name stays at the top and who's signed in at the foot, in sight.
- A link may carry a count at its line's end (`.nav-count`), such as what's unread in a4a's inbox: `--accent-text` on `--accent`, as wide as its number. On a phone it sits on the corner of the page's icon. With nothing to count there's no count, and a screen reader hears it as part of the link: "Inbox 3 unread" (Inbox). Its number may be a span of its own, hidden from screen readers beside words for them, as a4a's is: it shows all the same, on a phone too.
- Who's signed in is at the foot: their initials, round, their name, and under it, in `--muted`, the roles they hold, in a few words, or that they hold none (`.me-who`: `.me-name`, `.me-roles`). A product has no administrator's mode to be in or out of: what the sidebar shows someone follows from those roles, and their own page says what each lets them do, and what gave it them. Their mark, name and roles are a link to that page (`.me > a`), and Sign out an icon button after it (`.me > button`, named by its `aria-label`).
- A page before the frame, such as signing in or setting up, is one card in the middle of the page: `body.lone` holding `main.card.lone-card` (Layout).
- The sidebar leaves out only the pages that would refuse someone. Each page still checks for itself who may use it.
- Under 760px the sidebar becomes a row of each page's icon, and screen readers still say each page's name. The foot keeps their initials alone, at the row's end, still the link to their own page, and screen readers still say who they are and their roles.
- **A bar of pages** (`nav.tab-bar`), which a product with many pages opts into: on a phone, the four or five pages people use most sit in a bar at the screen's foot, each its icon over its name, and More last, which opens every page, grouped and named as the sidebar lists them. a4a's are Inbox, Issues, Boards and Knowledge base. The bar stays at the foot as the page scrolls, clear of the home indicator, and steps aside while the keyboard is up; on a touch screen each of its places is 44px at the least, as everything to tap is. The current page is marked as the sidebar marks it; More is, while its list is open, and on a page that's under it. The page's foot, a sticky foot and toasts sit above the bar. With the bar, the phone's row keeps the product's mark and the initials of who's signed in, and the row of icons goes.
- More is the sidebar's own list, made a popover (`nav#pages[popover]`), which More's button opens and closes with no script (`popovertarget="pages"`): it covers the screen down to the bar and scrolls on its own, and the page beneath holds still. More again, a page on the bar, or Escape closes it. A product that changes pages without loading one closes it as it goes (`hidePopover()`). On a wider screen the list is the sidebar's, as ever, and the bar isn't there.
- On a phone the page reaches the screen's edges (`viewport-fit=cover`): the row of pages sits under the status bar, clear of rounded corners, and the page's foot clear of the home indicator (`env(safe-area-inset-*)`). On a touch screen (`pointer: coarse`) each page's icon, and everything else to tap, is 44px at the least.
- Which deployment this is sits across the top of the window, over the sidebar and the page, on every page and whoever's signed in: [EnvironmentBand](../EnvironmentBand/README.md). The sidebar starts below it.
- A word about the app itself, offline or a new version ready, sits above the page: [Notice](../Notice/README.md).
- A page's head: the way back as crumbs (`nav.crumbs`, its links with a slash between them, as words or `.sep`, each level with the links), its title as its one h1 with badges beside it, what it is in `--muted`, and its facts in a row.
- A page's work sits in a column of 76rem at most, so its lines stay readable. A page whose work is wide, such as a board, a timeline, a table, a calendar or someone's workload, takes the window's whole width (`main.wide`, see Layout).

**Takes:** the product's name; the pages this person may use, each with its heading, name, address and icon, and those for a phone's bar, if it has one; who's signed in, and the roles they hold, in words; and the page.

**Markup:** `<body class="app">` with `aside.sidebar` (`.brand` with `.mark`, `nav` of `.group` headings and links, `.me` holding a link with `.avatar` and `.me-who`) and `.page` holding `main`. a5s builds it in `shell.js` from what its core says this person may use. A React `Shell` for a7c and a3t is proposed (`index.d.ts`).

With a bar of pages, the sidebar's `nav` has an id and `popover`, and the bar follows the sidebar, as its sibling (in a4a, both inside `#root`). Its links are the sidebar's, each an icon and its name in a `span`, with the current one's `aria-current="page"` and a count where there is one; More is a button, its icon the set's `more`:

```html
<aside class="sidebar">
  <a class="brand" href="/issues"><span class="mark" aria-hidden="true">a4</span><span>a4a</span></a>
  <nav id="pages" popover aria-label="a4a's pages">…every page, under its heading, as ever…</nav>
  <div class="me">…</div>
</aside>
<nav class="tab-bar" aria-label="Pages used most">
  <a href="/inbox"><svg class="icon" aria-hidden="true">…</svg><span>Inbox</span><span class="nav-count"><span aria-hidden="true">12</span><span class="hidden">12 unread</span></span></a>
  <a href="/issues" aria-current="page"><svg class="icon" aria-hidden="true">…</svg><span>Issues</span></a>
  <a href="/boards"><svg class="icon" aria-hidden="true">…</svg><span>Boards</span></a>
  <a href="/articles"><svg class="icon" aria-hidden="true">…</svg><span>Knowledge base</span></a>
  <button type="button" popovertarget="pages"><svg class="icon" aria-hidden="true"><!-- more --></svg><span>More</span></button>
</nav>
<div class="page"><main>…</main></div>
```

The preview is a static rendition, drawn in a box rather than the whole window; a phone's bar, and the list More opens, are drawn in place in a box a phone's width.
