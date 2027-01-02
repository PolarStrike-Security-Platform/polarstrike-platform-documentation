---
description: "Find your way around the Console: the top bar, the section bar, the navigation menu, search, the user menu, the banners and the lock screens."
tags: [Platform, Console, Navigation]
publishedAt: "2026-11-20"
updatedAt: "2027-01-02"
---

# Console layout and navigation

Every page in the Console shares the same frame: a top bar, a section bar under it, and a navigation menu that slides in from the left. This page names each part and what it does.

| You want to | Read |
| --- | --- |
| Know what each control in the top bar does | [The top bar](#the-top-bar) |
| Move to another technology or section | [The navigation menu](#the-navigation-menu) |
| Find a page or a record by name | [Search the Console](#search-the-console) |
| Open your account, the documentation or sign out | [The user menu](#the-user-menu) |
| Understand a strip under the top bar or a locked page | [Banners and lock screens](#banners-and-lock-screens) |

## The top bar

<figure><picture><source srcset="../.gitbook/assets/platform-access-shell-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-shell.webp" alt="The Console top bar with the navigation menu, search, scope menu, Ask Vela, notifications and the user menu"></picture><figcaption><p>The top bar</p></figcaption></figure>

1. **Open navigation menu** opens the navigation menu of the technology you are in. See [The navigation menu](#the-navigation-menu).
2. **Find apps, nodes, policies, events, dashboards, and more** searches pages and records. Press **Ctrl K** to jump to it from anywhere. See [Search the Console](#search-the-console).
3. **The scope menu** shows the tenant you work in, here **Default Tenant**, or **Platform administration**. Select it to switch. See [Switch tenant or platform scope](../realms/switch-scope.md).
4. **Ask Vela** opens the assistant. See [Ask Vela from the Console](../vela/ask-vela.md).
5. **Notifications**, the bell, shows how many notifications you have not read and opens the latest ones. See [Read and manage notifications](../notifications/notification-center.md).
6. **The user menu**, your initials, opens your account, the theme, the documentation and **Logout**. See [The user menu](#the-user-menu).

Selecting **PolarStrike Security Platform** next to the menu button opens the home page of the technology you are in.

Under the top bar, the section bar names the part you are in, here **IDENTITY & ACCESS**. Select the name to switch to another part, or select a tab next to it to open one of its pages.

## The navigation menu

<figure><picture><source srcset="../.gitbook/assets/platform-access-nav-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-nav-sheet.webp" alt="The navigation menu open over the page, with the switcher, the Jump to box, the section groups, the Account group and the Documentation link"></picture><figcaption><p>The navigation menu</p></figcaption></figure>

1. **The switcher** shows where you are, here **Management**. Select it to go to another place. **Technologies** lists the technologies this deployment has. **Administration** lists **Infrastructure** and **Management**. A badge next to a technology shows a License condition such as **Grace period**, **License expired**, **Locked** or **Not licensed**.
2. **Jump to…** filters the sections as you type.
3. **The section groups** list every page, grouped the way the section bar groups them.
4. **Account** stays pinned at the bottom everywhere: **Account**, **Approvals**, **Ask Vela** and **Notifications**.
5. **Documentation** opens this documentation.

The menu shows only the pages you have permission to open. If you open a link to a page you may not see, the Console takes you back to the last page you could open and says **You do not have permission to access that page.**

## Search the Console

<figure><picture><source srcset="../.gitbook/assets/platform-access-search-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-search.webp" alt="Console search with the word node typed, matching pages, dashboards and Nodes listed in groups, and keyboard hints at the bottom"></picture><figcaption><p>Searching the Console</p></figcaption></figure>

Select the search box in the top bar, or press **Ctrl K**, and type a page name, a record name or a word.

1. **Pages** lists the pages you may open whose name matches, each with the section it belongs to.
2. **A result** opens when you select it or press **Enter** on it.
3. **Dashboards** and the groups below it list matching records, such as dashboards and Nodes, with the place they live.
4. **The keyboard hints** at the bottom: the arrow keys move through the results, **Enter** opens one and **Esc** closes the search.

| You type | The search shows |
| --- | --- |
| Nothing | **Recently viewed** pages and **Jump to** shortcuts such as **Dashboards**, **Discover** and **Alerts** |
| One character or more | **Pages** whose name matches |
| Two characters or more | Records in groups such as **Dashboards**, **Detection Rules**, **Alerts**, **Nodes**, **Indexes**, **Data Views**, **Users** and **Roles**, a few per group, each group with **View all** |

The last row offers to search Telemetry for what you typed in Discover.

## The user menu

<figure><picture><source srcset="../.gitbook/assets/platform-access-user-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-access-user-menu.webp" alt="The user menu open under the initials, with Account, Documentation, API documentation and Logout"></picture><figcaption><p>The user menu</p></figcaption></figure>

1. **Account** opens your profile, preferences, sign-in methods and sessions. See [Manage your profile and preferences](../account/manage-your-profile.md).
2. **Logout** signs you out of this browser. Your other sessions stay signed in. See [Review your sessions](../account/review-your-sessions.md).

Between them, **Appearance** sets the theme to **Light**, **Dark** or **System**, which follows your device. The choice applies at once and is saved to your account. **Documentation** opens this documentation in a new tab, and **API documentation** opens the API reference of this Control Plane in a new tab. See [API reference](../reference/api.md).

## Banners and lock screens

A strip under the top bar tells you about a condition that affects the whole deployment:

| Strip | When it appears | What to select |
| --- | --- | --- |
| A notification | A notification is meant to be seen at once | **View**, or the button that marks it read |
| A licensing condition | The License needs attention. See [Licensing states](licensing-states.md). | **Review licensing** |
| **N nodes report degraded health.** | More than two Nodes report degraded health | **Review nodes** |

When the License does not let you into a technology, the Console shows a lock screen in place of its pages, for example **Atlas is not licensed** or **Atlas is locked**. **Management** and **Infrastructure** are never locked this way. See [Troubleshoot licensing locks](../troubleshooting/troubleshoot-licensing.md). Indexers and Indexes belong to the platform, so you manage them without Atlas too, under **Infrastructure**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Cannot reach the control plane** | The Control Plane did not answer. You are still signed in. | Wait: the Console tries again every few seconds. If it stays, ask the person who runs the Control Plane. |
| **Selected scope unavailable** | The tenant or platform scope you chose could not be confirmed, for example because your role there was removed. | Select **Return to sign-in scope**. |
| **This page belongs to Platform administration** | You opened a deployment page from inside a tenant. | Choose **Platform administration** in the scope menu. See [Switch tenant or platform scope](../realms/switch-scope.md). |
| **This page belongs to a tenant** | You opened a page that only a tenant has, for example the page of one user, from Platform administration. | Choose the tenant in the scope menu. |
| The sign-in page with **You were signed out after a period of inactivity.** | Your session was idle for too long. | Sign in again. See [Sign in to the Console](../account/sign-in.md). |

## Next steps

- [Tenants and scopes](realms-and-scopes.md)
- [Switch tenant or platform scope](../realms/switch-scope.md)
- [Manage your profile and preferences](../account/manage-your-profile.md)
