# Apple Notes for Blogger

An Apple Notes–inspired theme for [Blogger](https://www.blogger.com), made with love by [@muddassirhq](https://github.com/muddassirhq).

**Live demo:** [notesapple.blogspot.com](https://notesapple.blogspot.com) · Also running on my own blog, [muddassirhq.blogspot.com](https://muddassirhq.blogspot.com)

![Apple Notes for Blogger in light mode](screenshots/light.jpg)

| Dark mode | Gallery view |
|---|---|
| ![Dark mode](screenshots/dark.jpg) | ![Gallery view](screenshots/gallery.jpg) |

![On iPhone: notes list, folders drawer and a note in dark mode](screenshots/mobile.jpg)

## The story

I didn't grow up with a laptop or easy internet, but software and the web always fascinated me. A website felt like the easiest way to make a mark, to own a small corner of the internet.

That curiosity led me to Blogger. I asked a classmate to create a Gmail account for me and share the password. He forgot it, so I made a new one at an internet café. The next year, at a community welfare centre, I met an older student with a Nokia touch phone and asked to borrow it for a while. On that tiny screen, I created my first blog.

I never updated it. Over the next ten years I started blog after blog, but never managed to customise one or keep it going. In undergrad I spent library hours browsing other people's blogs. Honestly, I wanted to learn how they made them so beautiful more than I wanted to write. I tried. What I built was never usable.

This time, with God's grace, I finally did it. This theme is for that kid with the borrowed phone, and for anyone who just wants to write, old school, in a corner of the internet that feels like their own.

## Features

- Three panes, just like Apple Notes: folders, notes list, note view
- Every note in the list, grouped by date (Today, Yesterday, Previous 7 Days…)
- Pinned notes: give any post the label `pinned` and it stays at the top
- Gallery view toggle with photo thumbnails
- Search that filters the list as you type (press Enter for full-text search)
- Light, dark and auto modes, remembered per reader
- iPhone-style mobile layout with a Folders drawer and a bottom toolbar
- Comments, a contact form and a pageviews graph, all styled to match
- Inter font with Apple's gold accent
- Ready for Google AdSense, with ad slots that stay invisible until you use them

## Install

1. Back up your current theme: **Theme → ▾ (next to Customize) → Backup**.
2. Open **Theme → ▾ → Edit HTML**.
3. Select everything, paste the contents of [`theme.xml`](theme.xml) and click **Save**.

You can also upload `theme.xml` from the **Restore** option in the same menu.

## Recommended settings

| Setting | Where | Value |
|---|---|---|
| Allow blog feed | Settings → Site feed | Full (the notes list and gallery read from it) |
| Comment location | Settings → Comments | Embedded |
| Comment moderation | Settings → Comments | Always, if you allow anonymous comments |

## Running ads

The theme is ready for Google AdSense.

1. In Blogger, open **Earnings → Create AdSense account** and wait for approval.
2. **Auto ads** start working on their own. On phones, the layout moves up to make room for banner ads, so nothing gets covered.
3. Want ads in fixed places? Go to **Layout** and add an **AdSense** gadget to:
   - **Ads below each note**: shows after every post, above the comments
   - **Sidebar**: shows under your folders

Empty ad slots stay invisible, so the theme looks clean until you add ads.

## Customize

- **Colours:** edit the `--an-*` variables at the end of the `<b:skin>` block (light and dark sets).
- **Column widths:** `.container { grid-template-columns: 280px 360px 1fr; }`
- **Widgets:** add, remove or reorder them from **Layout** in Blogger.

A heads-up: Blogger templates are XML with Blogger's own `b:`, `data:` and `expr:` tags. Expect some trial and error.

## Credit, please 💛

If you use this theme, please keep the **"Theme by @muddassirhq"** link in the sidebar and the note at the top of `theme.xml`. It helps others find this project and the story behind it. A ⭐ on the repo or a mention on your blog would make my day.

## License

[GPL-3.0](LICENSE). You can use, modify and share it, including commercially. Modified versions you distribute must stay GPL-3.0 and keep the copyright and license notices.

## Thanks to

- [Blogger Help Center](https://support.google.com/blogger/answer/176245)
- [Custom Blogger theme tutorial](https://www.youtube.com/watch?v=hyWLsqdsuoY) and its [source code](https://github.com/livebloggerofficial/Custom-Blogger-Theme)
- [bloggercode.orbiona.com](https://bloggercode.orbiona.com/), the most complete guide to Blogger's template syntax I found

Contributions, issues and pull requests are welcome.

— Muddassir ([@muddassirhq](https://github.com/muddassirhq))
