<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/icon-dark.png" />
    <img src=".github/assets/icon-light.png" alt="Nimbra" width="128" height="128" />
  </picture>

  <h1>Nimbra Docs</h1>

  <p><strong>Blazing fast mail. No bloat.</strong></p>

  <p>
    The user guide for <a href="https://nimbra.me">Nimbra</a>, the calm, fast email client: every feature of the desktop app on Mac, Windows and Linux,<br />
    and of the apps for <a href="https://github.com/nimbra-mail/ios">iPhone and iPad</a> and <a href="https://github.com/nimbra-mail/android">Android</a>, each in its own section.
  </p>

  <p>
    <a href="https://doccupine.com/"><img src="https://img.shields.io/badge/built%20with-Doccupine-8b7cff?style=flat" alt="Built with Doccupine" /></a>
    <img src="https://img.shields.io/badge/pages-MDX-555?style=flat&logo=mdx&logoColor=white" alt="Written in MDX" />
    <img src="https://img.shields.io/badge/Next.js-16-black?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
    <a href="https://nimbra.me/discord"><img src="https://img.shields.io/badge/chat-Discord-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord" /></a>
  </p>

  <p>
    <a href="https://docs.nimbra.me">Read the docs</a> ·
    <a href="#whats-inside">What's inside</a> ·
    <a href="#run-it-locally">Run it locally</a> ·
    <a href="#writing-a-page">Writing a page</a> ·
    <a href="https://nimbra.me/download">Download Nimbra</a> ·
    <a href="https://nimbra.me/discord">Discord</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/showcase-dark.png" />
    <img src=".github/assets/showcase-light.png" alt="The Nimbra Docs home page: the Desktop, iOS and Android tabs across the top, the guide's chapters in the sidebar, and Welcome to Nimbra with a screenshot of the app's main window." />
  </picture>
</p>

## What's inside

The docs follow the apps as they are on `main`, written for the people who use them, in the apps' own words for every button, menu and setting.

- **Desktop.** Install on macOS, Windows and Linux, add Gmail, Microsoft, iCloud, Fastmail and any IMAP or JMAP account, then read, organise and write: the sidebar and the list, Spaces and inbox categories, labels and folders, snooze and reminders, filters and Gatekeeper, search with every operator, Send later and Undo send, signatures, aliases and templates.
- **AI.** Writing help with eight providers, and assistants such as Claude and Cursor working with your mail over MCP, with every tool they can call.
- **Make it yours.** Appearance, every keyboard shortcut and preset, the command palette, the menus, 25 languages, and a reference of every setting with its default.
- **Privacy and security.** What stays on your device, what leaves it and when, S/MIME, backups, updates, and help when something goes wrong.
- **iOS and Android.** Their own sections: adding accounts, the inbox and its swipes, reading and writing, snooze, Spaces, search, notifications and every setting.

## Built with Doccupine

The site is made with [Doccupine](https://doccupine.com/), which turns a folder of MDX pages into a complete documentation site: the sidebar and the section tabs, light and dark themes, search, an AI assistant that answers from the docs, and an MCP server so AI tools can read them too. The pages live in [`docs/`](docs), and Doccupine builds the Next.js app from them into `nextjs-app/`, which is generated and never committed.

## Run it locally

You need [Node.js](https://nodejs.org) 22.19 or later.

```bash
npx doccupine          # live preview on http://localhost:3000, updated as you save
npx doccupine build    # generate nextjs-app/ once, for a deploy
```

To build the production site:

```bash
npx doccupine build
cd nextjs-app && pnpm install && pnpm build
```

## Where things live

| Path            | What                                                                  |
| --------------- | --------------------------------------------------------------------- |
| `docs/*.mdx`    | The desktop app, the site's first section                             |
| `docs/ios/`     | The iOS section                                                       |
| `docs/android/` | The Android section                                                   |
| `sections.json` | The tabs: Desktop, iOS and Android, with Download and Release notes   |
| `theme.json`    | Nimbra's colors (the `Nimbra` variables from the Figma file) and logos |
| `fonts.json`    | Geist, as in the apps                                                 |
| `config.json`   | The site's name, description, address and preview image               |
| `links.json`    | The links at the foot of every page                                   |
| `public/`       | The logos and the apps' screenshots                                   |

## Writing a page

- **Write for the person using the app.** Plain, calm and short, in the second person, with sentence-case headings and no em dashes.
- **Use the app's own words.** Buttons, menus and settings in bold, as the app shows them: **Settings › Accounts**.
- **Keys with `<Kbd>`.** `<Kbd>Mod+K</Kbd>` shows ⌘K on a Mac and Ctrl+K everywhere else.
- **Place it in the sidebar** with the page's frontmatter: `category`, `categoryOrder`, `order` and a [Lucide](https://lucide.dev/icons) `navIcon`.
- **Keep component tags at the start of a line.** An indented closing tag right after a list is read as part of the list.
- **Change the docs with the feature**, in the same pull request when you can, so the guide never falls behind the app.

## Contributing

Spotted something wrong or missing? Open an issue or a pull request. For anything about the apps themselves, start at [nimbra-mail/desktop](https://github.com/nimbra-mail/desktop).
Questions or ideas? Talk to us on [Discord](https://nimbra.me/discord).
