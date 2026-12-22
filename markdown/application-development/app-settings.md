---
title: Settings panel
description: The Settings panel contains configuration for your account, appearance, editor behavior, agents and models, MCP servers, chat, integrations, and updates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/app-settings.html
release: australia
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 8
keywords: [Settings panel, Ways to open the panel, Settings sections, Profile, Appearance, Editor, Instance, Integrations, Updates, Advanced, Search settings, Mode, Radius, Code font size, Chat, Agents and ACP, MCP, Privacy and data, Plugin manager, Default settings]
breadcrumb: [Configuring Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Settings panel

The Settings panel contains configuration for your account, appearance, editor behavior, agents and models, MCP servers, chat, integrations, and updates.

## Ways to open the panel

You can open the Settings panel in the ways shown in the following table.

|Method|Action|
|------|------|
|Keyboard shortcut|Cmd+, \(macOS\) or Ctrl+, \(Windows\)|
|Activity Bar|Select the gear icon at the bottom of the Activity Bar|
|Command palette|Run **Open Settings**|

The Settings panel opens as a tab in the editor area. Only one Settings tab can be open at a time. If you open Settings while the tab is already open, Lux Lab switches to it. The gear icon, the keyboard shortcut, and the **Open Settings** command always open the **General** category.

## Settings sections

The panel's sidebar lists the categories in the following table. To find a setting in any category, use the **Search settings** field at the top of the panel. When the panel is narrow, the sidebar collapses behind a menu button.

|Section|Description|
|-------|-----------|
|General|Your account, including your profile and ServiceNow instance connection, plus updates, privacy, and advanced options|
|Appearance|Mode, theme colors, radius, dark surface depth, and code font size|
|Editor|Line numbers, minimap, word wrap, tab size, format on save, and auto save|
|Agents and ACP|Where the chat gets its models, installed agents, and custom model providers|
|MCP|MCP servers, config files, and the MCP bridge|
|Chat|Custom system prompt and voice options|
|Integrations|Figma token|
|Plugin manager|Settings that installed plugins add|

**Note:** The Settings tab replaces the earlier Settings dialog, the Manage models &amp; agents dialog, and the MCP Servers tab. Use the **Agents and ACP** and **MCP** categories instead.

## Profile

The Profile row, in the **Account** section of the **General** category, shows the account that the active agent is signed in with. The name and email are read-only. You can't edit them, and Lux Lab doesn't save them. If the agent uses an API key or reports no account details, the fields show a message instead of a name and email. The row has the fields in the following table.

|Field|Description|
|-----|-----------|
|Name|Your name, from the account that the active agent is signed in with|
|Email|The email address of that account|
|Profile picture|Your avatar. Select it to open the avatar menu.|

The avatar menu has the following controls:

-   **Choose preset** — Displays built-in avatars to select from.
-   **Upload photo** — Uploads a custom profile image.
-   **Reset to default** — Returns to the default avatar. This option appears only after you set an avatar.

## Appearance

The Appearance category sets the mode, theme colors, radius, dark surface depth, and code font size.

## Theme

The **Mode** control sets whether the app uses a light or dark appearance. The options are **System**, which follows your operating system setting, **Light**, and **Dark**.

## Themes

A theme is a set of three brand colors that customize the app color palette, as described in the following table.

|Color|Description|
|-----|-----------|
|Primary|Main accent color used for active states and highlights|
|Accent|Secondary accent color|
|Neutral|Neutral or background color|

Select a theme in the gallery to apply it. The active theme shows an **Active** badge. To change the colors, select **Customize colors**, which has the following controls:

-   **Primary**, **Accent**, and **Neutral** — Sets each brand color.
-   **Shuffle** — Randomly generates a new color combination.
-   **Save as custom theme** — Saves the current colors as a theme with a name that you enter.

To delete a theme that you saved, hover over it in the gallery and select **×**. You can't delete the preset themes.

## Dark surface depth

When dark mode is active, **Dark surface depth** controls how much surface elevation contrast Lux Lab applies. Use the slider to choose one of four positions, from **Flat** to **Deep**. Deeper settings give more contrast between layered surfaces.

## Radius

The **Radius** control sets how rounded the corners of controls and cards are. The options are **None**, **S**, **M**, **L**, and **XL**. The default is **M** for new installs and after you reset to defaults. If you chose a different radius before, Lux Lab keeps your choice. The setting applies to every theme, and to the chat composer, panels, and editor tabs.

## Code font size

The **Code font size** control sets the font size in code editors and diffs. Enter a size from 10 to 24, or use the plus and minus buttons. The default size is 13.

## Editor

The Editor category controls how code is displayed and saved in the editor, as described in the following table.

|Setting|Description|
|-------|-----------|
|Line numbers|Sets how line numbers appear in the gutter: **On**, **Relative**, or **Off**. The default is **On**.|
|Minimap|Shows a zoomed-out overview of the file on the right. On by default.|
|Word wrap|Wraps long lines instead of scrolling sideways. Off by default.|
|Tab size|Sets the number of spaces per tab, from 1 to 8. The default is 2.|
|Format on save|Formats the file each time that you save it. Off by default.|
|Auto save|Writes unsaved changes to disk automatically. Off by default.|

## Agents and ACP

The **Agents and ACP** category sets where the chat gets its models. The page has two cards: **Agents**, which uses your installed agents, and **Custom models**, which uses your own model providers. The chat picker uses either agents or custom models, never both at once.

The **Agents** card lists the agents that are installed and the agents that are available from the registry. You can search the list, refresh it, install an agent, update an installed agent when an update is available, and remove an agent. The agents come from a third-party registry that isn't signed, so install only agents that you trust.

The **Custom models** card has a **Use custom models** switch, which is off by default, and an **On** or **Off** badge. When you turn on custom models, the chat picker lists your custom models and agents are paused. The **Agents** card is dimmed and shows a **Turn off custom models** button. If a chat is running when you switch in either direction, Lux Lab asks you to confirm. Select **End chat and switch** to stop the chat and switch, or select **Cancel** to leave things as they are. Select **Providers and endpoints** to show or hide the provider settings, which have two parts. In **Providers**, select a provider from the **Select provider** list to see its connection options. In **Custom endpoints**, select **Add endpoint** to add a compatible endpoint with a base URL and key. Expand an endpoint to enable, disable, or remove its models individually. For the fields that you enter for a custom endpoint, see [Agent chat harness](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/agent-chat-harness.md).

## MCP

The **MCP** category manages the Model Context Protocol \(MCP\) servers that your agents use. It has the following sections:

-   **Custom servers** — Lists the servers that you add. You can search and refresh the list, add a server, and open a server's details to see its tools, resources, prompts, and connection, and to turn the server on or off for each installed agent.
-   **Lux Lab servers** — Lists the servers that Lux Lab provides.
-   **Config files** — Shows the agent configuration files that hold MCP server settings, with their paths.
-   **Restart MCP bridge** — Restarts the bridge if a server stops responding.

## Chat

The Chat category has the following settings:

-   **Custom system prompt** — Adds your instructions to every chat. Leave the field empty to use the default.
-   **Hey Lab wake word** — Starts dictation when you say "Hey Lab". Lux Lab uses the microphone while the app is open. Off by default.

## Instance

The **ServiceNow instance** row, in the **Account** section of the **General** category, shows the instance that you're connected to and your user name. A status badge shows **Connected** or **Offline**. Select **Sign out** to disconnect, or **Sign in** to connect.

## Integrations

The **Figma** section connects Lux Lab to Figma for design-to-code workflows directly from the app. Enter a Figma personal access token in the **Figma token** row so that Lux Lab can fetch Figma frames. You can save, validate, and remove the token.

## Plugin manager

The **Plugin manager** category lists the settings that installed plugins add. Each plugin that contributes settings has its own section. If no installed plugin adds settings, the category is unavailable in the sidebar.

## Updates

The Updates section shows the installed Lux Lab version and whether it's up to date. Select **Check for updates** to look for a new version. When an update is available, select **Download update**, and then select **Install and restart** when the download finishes.

## Privacy and data

The **Usage data sharing** control sets whether Lux Lab shares usage data to help improve the product. The options are **On** and **Off**, and sharing is on by default. Lux Lab doesn't collect your code, files, or conversations.

## Advanced

The Advanced section has the controls in the following table.

|Control|Description|
|-------|-----------|
|settings.json|Select **Open** to edit all settings as JSON in the editor.|
|Layout|Select **Reset Layout** to restore the default panel layout. This reloads the window.|
|Reset to defaults|Select **Reset…** to reset the app to its defaults. For what the reset clears, see Default settings.|

## Default settings

To reset the app, go to the **Advanced** section and select **Reset…** next to **Reset to defaults**. Lux Lab asks you to confirm. The reset clears workspace registries, settings, credentials, and cached agents and skills. Lux Lab downloads the cached agents and skills again from the store afterward. Your work items and project files on disk are kept. The app reloads after the reset.

**Parent Topic:**[Configuring Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configuring-lux-lab.md)

