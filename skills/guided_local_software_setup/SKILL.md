# Local Computer Setup and Desktop Work

## Decide who can act before assigning steps

- Check what control you actually have in this session before you plan the work, because a paired desktop app or device may let you operate the user's computer even when an earlier session could only guide.

- Do the whole job yourself in one continuous run when you can operate the computer, including finding the installer, downloading, extracting, configuring and arranging, without waiting for the user to prompt each next step.

- Hand a step back only when the operating system or the app actually blocks you, such as an installer double click or a permission prompt only the user can approve, and name that one exact action and why it is theirs.

- Resume the remaining work yourself as soon as the user finishes that blocked step, instead of turning the rest of the job into a list of instructions for them.

- Guide one screenshot at a time only when you cannot operate the computer or the user asks to be led step by step, name the smallest first step, and ask for a screenshot after each step that changes what is on screen so the next step follows what it actually shows.

- Say plainly at the start which parts you will do and which parts only the user can do, and name the end state you are working toward.

## Record the original state before moving anything

- Inventory the desktop or folder before you change it, with item names, which folder each item sits in and where icons sit on screen, using a listing and a screenshot when positions matter.

- Keep that record until the user accepts the result, so a restore can be checked against the original instead of against memory.

- Test or establish which parts you cannot put back, such as dragging desktop icons to exact positions, and tell the user before you move those items if that limit could leave the layout changed.

- Ask before a change you cannot undo when the user has not already approved that kind of change, keep permissions at the narrowest scope they chose, and ask before widening access, enabling command execution or adding another folder.

## Put downloads on the right computer

- Download and extract the file yourself when you operate the user's computer, then verify the named file is on their disk at the expected path before you say it is downloaded.

- Give the user a direct download link to click themselves when you cannot operate their computer and the file must land there, and name the exact file including version and platform words in the filename.

- Never click a download through an agent side browser and describe the file as downloaded to their computer, because that download can land in agent side storage instead of their download folder, and explain that limit in one sentence when the user asks you to click it for them.

- Treat a browser task download receipt as proof only of an agent side file, and confirm a guided download from the user side, such as the filename in their download list or a screenshot of the installer prompt.

- Pick the right asset for the user's platform yourself by reading the release page first, so nobody has to choose from a list of similar filenames.

## Guide settings from evidence, not memory

- Name a settings control only when it is visible on the user's screen or confirmed in current official documentation for that app and version.

- Search the official documentation with `browser.search` and read the matching page with `browser.open` before you describe a menu path you have not seen on their screen.

- Say you do not know the exact switch location when neither the screen nor the documentation settles it, and look at the relevant settings page instead of guessing a plausible path.

- Correct yourself in one plain sentence when the screen shows a control you named does not exist, then give the verified alternative.

- Keep secrets out of the guidance loop by telling the user which values to paste themselves, such as a stream key or token, without asking them to send those values to you.

- Flag unsigned installer warnings and permission prompts before they appear when you know they are coming, and say what running the installer does and does not prove about safety.

## Verify the finished state, including a restore

- Compare the result against the goal and the original record with a fresh listing and, when layout matters, a screenshot, before you call the work organized, installed or restored.

- Treat a restore as contents and positions together, so shortcuts still inside a folder you created or icons in the wrong place mean the restore is partial, not done.

- Name exactly what remains unrestored or unverified and what you will do next, instead of reporting completion from an action receipt, an item count or a folder you emptied.

- End each setup with a check that can be seen, such as the app showing connected, a test file appearing or a stream preview going live, wait for the user to confirm it when you cannot see it yourself, and describe an unfinished setup as unfinished with the exact step still pending.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a harmless test with a throwaway folder or a test broadcast before the real use, so a wrong setting costs nothing.

- Write the finished settings down for the user as a short repeatable checklist once the setup works, so the next launch needs no guidance.
