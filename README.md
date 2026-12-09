# Apple Notes for Blogger

An Apple Notes–inspired theme for [Blogger](https://www.blogger.com), made with love by [@muddassirhq](https://github.com/muddassirhq).

**Live demo:** [notesapple.blogspot.com](https://notesapple.blogspot.com) · Also running on my own blog, [muddassirhq.blogspot.com](https://muddassirhq.blogspot.com)

![Apple Notes for Blogger in light mode](screenshots/light.jpg)

| Dark mode | Gallery view |
|---|---|
| ![Dark mode](screenshots/dark.jpg) | ![Gallery view](screenshots/gallery.jpg) |

![On iPhone: notes list, folders drawer and a note in dark mode](screenshots/mobile.jpg)

## The story

I always wanted a small corner of the internet that was mine.

Software fascinated me for as long as I can remember. I did get my hands on a laptop now and then, but never long enough, or freely enough, to actually learn or make anything. Websites looked like the one place where someone like me could still leave a mark. That's how I found Blogger.

I didn't even have an email address. So I asked a classmate to make a Gmail account for me. He did, told me the username, and then forgot the password. We couldn't get it back. That username was gone forever, and with it the very first thing on the internet that was supposed to be mine. I was heartbroken.

I made a new account at an internet café and kept going. A year later, at a community welfare centre, I met an older student who had a Nokia touch phone. I asked him if I could borrow it for a little while, and he said yes. On that tiny screen, I made my first blog.

I never updated it.

For the next ten years, blogs came and went. I'd start one, try to make it look like the beautiful blogs I admired, fail, and quietly leave it. In undergrad I spent hours in the library, not reading books, but reading other people's blogs. Honestly, I didn't care much about the words. I wanted to know how they made them look like that. I tried again and again, and nothing I built was ever good enough to use.

This year, with God's grace, I finally made it.

This theme is for the kid who lost his first email before he could use it, and for the boy who borrowed a stranger's phone to make his first blog. If you've ever wanted a little corner of the internet that feels like home, this one is yours too.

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
- Reading time under each note, and a `highlight` class for yellow-marker text
- Change the colours from Blogger's Customize panel, no code needed
- Footer links you manage from Layout
- Ready for Google AdSense, with ad slots that stay invisible until you use them
- Pages in the sidebar, each with a page icon, and pages that open like notes
- Tables with rounded borders that scroll sideways on phones
- Pull down to refresh on phones
- A **Write a comment** button, so Blogger's comment box only loads when someone wants to write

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
| Mobile theme | Theme → ▾ (next to Customize) → Mobile settings | **Desktop**, or phones get Blogger's plain mobile theme. The Save button moves up after you pick Desktop |

### Comments, or no comments

Many blogs don't want comments, and that's fine. Set **Settings → Comments → Comment location** to **Hide** and the comments section, count and button disappear from every note. To close one post only, open it in the editor, then **Post settings → Comments → Don't allow, hide existing**. If you choose **Don't allow, show existing**, old comments stay and the Write a comment button goes away.

### Pages in the sidebar

| Want to | Do this |
|---|---|
| Hide the whole Pages group | **Layout →** the Pages gadget **→** turn it off, or remove it |
| Hide one page but keep it published | **Layout → Pages gadget → Edit**, untick that page |
| Show a new page | Same place, tick it. Blogger doesn't add new pages on its own |

## Want a digital garden instead?

[Sliding Garden](https://github.com/muddassirhq/sliding-garden-blogger-theme) is a sister theme built on the same look: notes slide in as panes, `[[wiki links]]` connect them, every note shows its backlinks, and a garden map shows the whole blog. See it live at [slidinggarden.blogspot.com](https://slidinggarden.blogspot.com).

## Running ads

The theme is ready for Google AdSense.

1. In Blogger, open **Earnings → Create AdSense account** and wait for approval.
2. **Auto ads** start working on their own. On phones, the layout moves up to make room for banner ads, so nothing gets covered.
3. Want ads in fixed places? Go to **Layout** and add an **AdSense** gadget to:
   - **Ads below each note**: shows after every post, above the comments
   - **Sidebar**: shows under your folders

Empty ad slots stay invisible, so the theme looks clean until you add ads.

## Customize

- **Colours (no code):** open **Theme → Customize → Advanced → Apple Notes colours** and pick your accent, buttons, highlight and sidebar colours. Dark mode keeps its own palette.
- **Colours (code):** edit the `--an-*` variables at the end of the `<b:skin>` block.
- **Highlight text in a post:** switch the post editor to HTML view and wrap words in `<span class="highlight">…</span>`.
- **Footer links:** in **Layout**, add a **Link List** gadget to *Sidebar footer links*.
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

— MuddassirHQ ([@muddassirhq](https://github.com/muddassirhq))
