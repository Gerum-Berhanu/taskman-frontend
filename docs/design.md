# Design

How Taskman Frontend should look and feel. Agents follow this when they add or change UI.

Taskman is a small workspace-and-task app. The interface should be obvious on first use. A person should know what to do without a tutorial.

## Principles

Simplicity comes first. Show the next useful action. Leave decoration out.

The user experience matters more than a full presentation. Prefer a clear list and one primary action over a dense dashboard.

Keep navigation shallow. Keep the screen calm. Give content room to breathe.

## Navigation

Page depth stops at two layers.

**Layer 1** is the home after sign-in: the list of workspaces.

**Layer 2** is one workspace. Tasks, members, summary, and export live on that surface.

Auth screens (sign in, register, verify the email code) sit outside the signed-in chrome. They are not a third app layer.

Do not add a third page for a task, a member, or settings. Open those as a sheet, dialog, or section on the current layer.

Keep destinations few. The signed-in chrome offers: the product name (back to workspaces), a light/dark toggle, and an account control for sessions and sign out. Do not grow a row of nav buttons.

A back control on layer 2 returns to the workspace list. That is the whole map.

## Layout

Use one column of content with a modest max width on large screens. On small screens, use the full width with comfortable side padding.

Prefer rounded corners on surfaces, buttons, inputs, and sheets.

Body text stays small enough that a useful amount of content fits on screen. Headings stay modest. Do not scale type up just to fill space.

Leave clear gaps between groups. Separate sections with space before adding lines or boxes.

Light and dark themes are both first-class. The toggle stays reachable in the chrome. Contrast must stay readable in both themes. Avoid pale gray text on pale backgrounds, and the reverse in dark mode.

The layout must work on desktop and on a phone. Touch targets stay large enough to tap. Nothing important depends on hover alone.

## Workspace screens

**Workspaces.** A simple list of names. Creating a workspace is the primary action. An empty list says so and offers that same action.

**One workspace.** The task list is the main content. Status summary can sit quietly above the list. Members, roles, and export belong on this same page, easy to find and easy to ignore until needed.

A task opens in place. Editing, assigning, and changing status happen there. Creating a task is one obvious action.

Respect role in the UI: viewers read, editors change tasks, owners manage members and destructive actions. Hide or disable what the current role cannot do. Do not send the user into a dead end.

## States

Every data view needs a loading state, an empty state, and an error state. Keep them short and specific.

When a request fails, say what failed and offer a retry when retry makes sense. Do not leave a blank screen.

Destructive actions ask for confirmation.

## Tokens

Use one shared set of tokens for color, radius, type, and space. Light and dark each define the color tokens. Components consume tokens; they do not invent local palettes.

Radius is rounded by default. Sharp corners are the exception, for things like a full-bleed divider.

Space uses a small scale with generous defaults between sections. Prefer fewer, larger gaps over many tight ones.

## Do not

Do not add nested page stacks, mega menus, or a sidebar of many links.

Do not crowd the header with actions. Put secondary actions inside the account control, a sheet, or the relevant section.

Do not use tiny type, low contrast, or cramped padding to fit more chrome.

Do not introduce a second visual language for one screen. New UI should look like it belongs to the same app.
