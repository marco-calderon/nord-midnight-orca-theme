# Nord Midnight for Orca

![Nord Midnight dark and light themes side by side](images/cover.png)

Nord, on a deeper background that is easier on the eyes.

Nord Midnight is based on [Nord for Orca](https://github.com/stablyai/orca-plugins/tree/main/plugins/nord-theme), which follows the [Nord](https://www.nordtheme.com/) color palette. It keeps Nord's calm, low-contrast colors for text, syntax and accents, and replaces its blue-gray surfaces with one darker background. The editor, sidebars and tabs blend into a single quiet canvas, which is easier on the eyes during long sessions. It includes two themes:

- **Nord Midnight** (dark): Nord's text, syntax and accent colors on one deep background, `#1C1E21`, for the editor, sidebars, tabs, cards and menus, with quiet `#3B4252` borders between them.
- **Nord Midnight Light** (light): Nord's Snow Storm and Polar Night colors on one background, `#E5E9F0`, with syntax colors darkened so each one meets WCAG AA contrast (4.5:1).
- **Nord Midnight Frameless** and **Nord Midnight Frameless Light**: the same colors in an islands layout. The editor, terminal, sidebars and active tab keep the theme background. The tab strips and the seams between split panels get a darker frame color. Dividers take the color of the surface they sit on, so no lines show between panels. Menus and popovers keep their outline.

Each theme comes with matching terminal colors.

## Screenshots

**Nord Midnight**

![Nord Midnight in Orca: the project sidebar, a TypeScript file, a terminal with git output and the file tree](images/dark.png)

**Nord Midnight Light**

![Nord Midnight Light in Orca: the project sidebar, a TypeScript file, a terminal with git output and the file tree](images/light.png)

**Nord Midnight chat**

![Nord Midnight on an Orca chat with Claude: a message, tool activity with a diff, inline code, a code block and a link](images/chat-dark.png)

**Nord Midnight Light chat**

![Nord Midnight Light on an Orca chat with Claude: a message, tool activity with a diff, inline code, a code block and a link](images/chat-light.png)

**Nord Midnight Frameless**

![Nord Midnight Frameless in Orca: sidebars, editor and terminal as panels without divider lines, on a darker frame](images/frameless-dark.png)

**Nord Midnight Frameless Light**

![Nord Midnight Frameless Light in Orca: sidebars, editor and terminal as panels without divider lines, on a darker frame](images/frameless-light.png)

**Nord Midnight Frameless chat**

![Nord Midnight Frameless on an Orca chat with Claude: a message, tool activity with a diff, inline code, a code block and a link](images/chat-frameless-dark.png)

**Nord Midnight Frameless Light chat**

![Nord Midnight Frameless Light on an Orca chat with Claude: a message, tool activity with a diff, inline code, a code block and a link](images/chat-frameless-light.png)

## Install

In Orca, open Settings → Plugins, search for **Nord Midnight** and install it. Then choose **Nord Midnight**, **Nord Midnight Light** or one of the Frameless themes in Settings → Appearance. The matching terminal colors are offered alongside each theme.

## Colors

| Part | Nord Midnight | Nord Midnight Light |
| --- | --- | --- |
| Background (editor, sidebars, tabs, cards, menus) | `#1c1e21` | `#e5e9f0` |
| Text | `#eceff4` | `#2e3440` |
| Hover and selection | `#434c5e` / `#4c566a` | `#d8dee9` |
| Borders and dividers | `#3b4252` | `#c8d0dc` |
| Text field and button outlines | `#434c5e` | `#b8c2d1` |
| Active tab underline | `#88c0d0` | `#5e81ac` |
| Links | `#88c0d0` | `#3b5e85` |

Borders sit only a step above the background so panels stay distinct without drawing the eye. Text fields, selects and outlined buttons get a slightly stronger outline so they still read as things you can type into or click. In the dark theme, Orca also gives text fields a faint `#282c33` fill from that outline color.

Chat colors:

| Part | Nord Midnight | Nord Midnight Light |
| --- | --- | --- |
| Your messages | `#2e3440` | `#d8dee9` |
| Bold text | `#eceff4` | `#2e3440` |
| Secondary text | `#9099ac` | `#4c566a` |
| Code blocks and tool output | `#1c1e21` | `#eceff4` |
| Inline code | `#8fbcbb` on `#3b4252` | `#1c7473` on `#eceff4` |
| Selected text | `#eceff4` on `#434c5e` | `#2e3440` on `#c8d0dc` |

Code blocks in the dark chat sit on the editor's `#1c1e21`, a step below the chat background (Orca lightens the chat to about `#26282c`), and inline code gets a raised chip. In the light chat both are a lighter `#eceff4` well. Every chat color meets the 4.5:1 contrast Orca requires, so none of them are dropped for its defaults.

The chat uses these colors only while **Match terminal interface** is off in Settings → Appearance → Chat UI. With it on, Orca colors the chat from the terminal theme instead.

The Frameless themes change only these colors:

| Part | Nord Midnight Frameless | Nord Midnight Frameless Light |
| --- | --- | --- |
| Frame (tab strips, seams between split panels, settings page) | `#0e0f11` | `#ccd3df` |
| Islands (editor, terminal, sidebars, active tab, cards, menus) | `#1c1e21` | `#e5e9f0` |
| Dividers (borders, sidebar sections, settings rows) | `#1c1e21` | `#e5e9f0` |
| Split divider | `#0e0f11` | `#ccd3df` |
| Menu and popover outlines | `#3b4252` | `#c8d0dc` |
| Your chat messages | `#2e3440` | `#e5e9f0` |
| Chat code blocks and tool output | `#0e0f11` | `#eceff4` |
| Chat selected text | `#eceff4` on `#434c5e` | `#2e3440` on `#9ba8be` |
| Links | `#88c0d0` | `#36577c` |

The chat sits on the frame color, so these chat colors change with it. Code blocks in the dark chat stay a step below the chat background. In the light chat, selected text needs a deeper `#9ba8be` to show on the `#ccd3df` frame, and links get a deeper `#36577c` to keep 4.5:1 contrast on it. All other chat colors are the same as in the main themes.

Orca themes can set colors only. Corner radius and the space between panels come from Orca, so the panels stay square. Orca already rounds the active tab and the settings cards.

Syntax colors in Nord Midnight Light:

| Scope | Color |
| --- | --- |
| Comments | `#4c566a` |
| Keywords | `#3b5e85` |
| Strings | `#577140` |
| Functions | `#0c7482` |
| Classes and types | `#1c7473` |
| Variables | `#2e3440` |
| Numbers | `#865b7f` |
| Constants | `#7f6614` |
| Tags | `#4b6c8c` |

Terminal colors:

| Color | Nord Midnight | Nord Midnight Light |
| --- | --- | --- |
| Background | `#1c1e21` | `#e5e9f0` |
| Text | `#d8dee9` | `#2e3440` |
| Cursor | `#88c0d0` | `#3b5e85` |
| Selection | `#434c5e` | `#c8d0dc` |
| Black / bright | `#3b4252` / `#616e88` | `#3b4252` / `#4c566a` |
| Red / bright | `#bf616a` / `#dc8088` | `#ae4751` / `#993e47` |
| Green / bright | `#a3be8c` / `#a3be8c` | `#567040` / `#4b6237` |
| Yellow / bright | `#ebcb8b` / `#ebcb8b` | `#7f6614` / `#775614` |
| Blue / bright | `#81a1c1` / `#81a1c1` | `#4b6c8c` / `#3b5e85` |
| Magenta / bright | `#b48ead` / `#b48ead` | `#865b7f` / `#774f6f` |
| Cyan / bright | `#88c0d0` / `#8fbcbb` | `#0c7482` / `#1c7473` |
| White / bright | `#e5e9f0` / `#eceff4` | `#5d6982` / `#7986a0` |

The dark terminal follows Nord's terminal colors, with bright black lifted to `#616e88` so dim text such as shell suggestions stays readable on the deeper background. In the light terminal every color except bright white meets WCAG AA contrast (4.5:1) on `#e5e9f0`, and the bright variants are deeper rather than lighter.

## Develop

```sh
orca plugin validate .
orca plugin dev load .
```

## License

MIT. Based on [Nord for Orca](https://github.com/stablyai/orca-plugins/tree/main/plugins/nord-theme) by Lovecast Inc. and the [Nord](https://www.nordtheme.com/) palette by Arctic Ice Studio.
