# Downright changelog

Generated from the native app CHANGELOG.md payload.

## 1.1.3 · Fixed

Typing with an input method, such as Chinese Pinyin, no longer makes paragraphs overlap, shows Markdown symbols across the page or scrolls it while you compose.

## 1.1.3 · Fixed

Typing a character next to a formula and deleting it right away no longer leaves the formula as plain Markdown.

## 1.1.3 · Fixed

Splitting an editor keeps the keyboard where you were working. Interrupted swipes return the page, and a new change notice no longer disappears when an older one finishes fading.

## 1.1.3 · Fixed

Drag a file toward the edge of the page to scroll. Dropping it in a split view places the caret in the pane you dropped it on, not the one you last typed in.

## 1.1.3 · Fixed

Downright leaves candidate selection and keyboard navigation to the input method while you compose text. Cut waits for the clipboard to accept the selection before removing it.

## 1.1.3 · Fixed

Source line numbers and wrap arrows follow the actual text rows, including the last paragraph and lines with a mix of Chinese, Latin text and emoji.

## 1.1.3 · Fixed

Quick Look releases the previous file sooner and limits how much of a large file it parses. Plain-text fallback keeps your selection, and heading shortcuts stay in the preview.

## 1.1.3 · Fixed

External edits now refresh everything a Markdown change affects, including text after an opening code fence. Accents that change Unicode form also update the affected ranges.

## 1.1.3 · Fixed

Version History keeps the files behind listed versions when it cannot save a cleanup, and retries later.

## 1.1.3 · Fixed

HTML export from the terminal refuses to overwrite your Markdown input. Checking a folder now reads one file at a time and finishes immediately for an empty folder.

## 1.1.3 · Fixed

A broken link no longer resets the current tab, split panes or undo history. If a file disappears just as you choose Take Theirs, your edits stay open.

## 1.1.3 · Fixed

Autosave waits for an input method to finish composing text and respects turning it off between an edit and the next save.

## 1.1.3 · Changed

After an update, What's New ends with a link to star Downright on GitHub. It stops appearing once you've used it.

## 1.1.2 · Fixed

Settings keeps the size you give it. Switching panes no longer snaps the window back to a fixed size, a pane makes the window taller only when its settings wouldn't fit, and Settings reopens at the size you left it.

## 1.1.2 · Fixed

Settings panes no longer show a scroll bar when there's nothing to scroll.

## 1.1.2 · Fixed

The icons in the round toolbar buttons, such as Find, stay centered in their circles.

## 1.1.2 · Fixed

Superscript numbers such as 10¹⁸ sit at one height and no longer leave a gap after them in the Reading typography preset.

## 1.1.1 · Fixed

The close, minimize and zoom buttons on the start window respond to clicks.

## 1.1.1 · Fixed

A window saved larger than the screen comes back within it, so you can reach every edge and resize it.

## 1.1.1 · Fixed

Restoring a session with many documents no longer stalls the launch. Only the document on screen loads right away; each of the others loads when you first select its tab.

## 1.1.1 · Fixed

The Document and Source labels in the toolbar stay readable when the window is in the background, in light and dark appearance, and with Increase Contrast turned on.

## 1.1.1 · Fixed

The document name in the toolbar takes the width it needs. Short names no longer sit in a wide empty box, and long names aren't cut off while there's room for them.

## 1.1.1 · Fixed

Open documents follow Increase Contrast and Reduce Transparency as soon as you change them in System Settings.

## 1.1.0 · Added

Navigate → Review Changes shows what changed in each passage when another app edits your file. Keep the new wording, restore the old text, or leave a comment. Copy Comments collects your feedback. Undo works for both Keep and Restore.

## 1.1.0 · Changed

The new app icon has light and dark versions and supports clear and tinted styles on macOS 26 and later.

## 1.1.0 · Changed

Long documents open faster. Downright does less work in the background while local files sit open.

## 1.1.0 · Changed

The app and Quick Look share more of their code, so Downright takes up less space on disk.

## 1.1.0 · Fixed

Closing a window frees the memory its document used. Switching to Source also releases formatting data that used to accumulate.

## 1.1.0 · Fixed

If another app replaces a file while Downright opens it, the editor shows the latest text. If macOS can’t start sending file changes, Downright checks the file periodically.

## 1.1.0 · Fixed

HTML exported from the app or down export stays safe to open when a document hides a quotation mark behind an accent character. A crafted link title or image description could run code in your browser.

## 1.1.0 · Fixed

Document Health checks the address in a link definition ([name]: address) wherever it sits in the file. It used to read the wrong text unless the definition was on the first line, so it missed bad addresses.

## 1.1.0 · Fixed

If a version can't be saved to a file's history, such as when the disk is full, the timeline no longer lists a version it can't open, and Downright tries again the next time.

## 1.1.0 · Fixed

down check stops as soon as piped text passes its 10 MB limit, instead of reading everything first.

## 1.1.0 · Fixed

Quick Look preserves a leading zero-width character after a file’s encoding marker.

## 1.0.31 · Added

Settings → General → Vertical tabs lists a window’s open documents beside the page instead of in the tab bar. Each icon is a tiny picture of its document. Put the list on the left or right, drag its edge to resize it, collapse it to icons, or open another file from New Tab. Off by default.

## 1.0.31 · Added

Copy Comments in the Review panel and the Edit menu copies a document’s open comments and suggestions with their passages and line numbers, ready to paste to a colleague or a coding agent.

## 1.0.31 · Added

After an update, a small notice says which version you're on. What's New lists every change since the version you had, even offline. Reopen it any time from Help → What's New in Downright.

## 1.0.31 · Added

Browse Markdown files in the Workspace folder tree and choose which folder it shows.

## 1.0.31 · Added

Copy the open file’s full path from the editor menu, document title, File menu, or Command Palette. Copy the file name from the editor or document title menu.

## 1.0.31 · Added

Use Copy Link to Document or down link to jump back to a local Markdown file and line from a note, terminal, or launcher.

## 1.0.31 · Added

Settings → Editor → Keep tables rendered leaves a table drawn when you click or select inside it. Editing the table still shows its Markdown. Off by default.

## 1.0.31 · Added

Settings → Editor → Keep single newlines as line breaks shows each line of a paragraph on its own line, on screen and in HTML and PDF exports. Off by default, and it never changes the file.

## 1.0.31 · Changed

Rest the pointer on Update Now to see everything an update changes, including the versions you skipped. It used to show one or two changes and cut off the rest. Full notes opens that version's release page.

## 1.0.31 · Changed

Right-clicking the document offers Cut, Copy, and Paste, and right-clicking a table offers Edit Table….

## 1.0.31 · Changed

One click runs a Command Palette result. Each command shows the menu it's in.

## 1.0.31 · Changed

Compare Files… compares the open document with one file you choose, and tells you when it needs a second file.

## 1.0.31 · Changed

Open the Workspace from the toolbar's ··· menu. It reopens on the folder you chose for that window.

## 1.0.31 · Changed

Settings → Updates shows your version, whether an update is ready, and when Downright last checked.

## 1.0.31 · Changed

Click the notice about changes made outside Downright to go to the first one. It stays up while your pointer is on it.

## 1.0.31 · Changed

The Document inspector's Structure list shows the paragraphs, lists, tables, and code between your headings, named by their first words.

## 1.0.31 · Changed

Plainer names: Asset Doctor is now Check Images, Render Targets is Compatibility, and Visual Debugger is Selection Details. The Command Palette still finds the old names.

## 1.0.31 · Changed

Settings explains each option right under it, in text that's easier to read.

## 1.0.31 · Changed

Updates arrive on Sparkle's hourly check, or right away when you choose Check for Updates. Downright no longer watches the update feed between checks.

## 1.0.31 · Changed

When another process asks Downright to quit with SIGTERM, Downright asks about unsaved edits and saves the open windows for next time.

## 1.0.31 · Fixed

Reopening Downright keeps your tabs in the order you left them.

## 1.0.31 · Fixed

Two-finger swipes between Document and Source start moving the page as soon as the swipe catches, even on long documents. Let go early and the page returns to the same reading position.

## 1.0.31 · Fixed

Editing a link reference definition updates its links elsewhere in the document right away.

## 1.0.31 · Fixed

Inline formulas and other attachments keep their positions while you edit nearby text.

## 1.0.31 · Fixed

Saving a UTF-8 file preserves a leading zero-width character after its encoding marker.

## 1.0.31 · Fixed

An underlined heading leaves the next heading visible and separately navigable.

## 1.0.31 · Fixed

Footnotes leave the unindented text that follows them visible.

## 1.0.31 · Fixed

Task checkboxes inside blockquotes appear in the document and can be toggled.

## 1.0.31 · Fixed

Keep Mine and Take Theirs ask again if the text on disk changes while you are deciding. Unsaved edits stay in the editor until you choose.

## 1.0.31 · Fixed

Undo and redo after an external change use the latest saved version to tell you whether you have unsaved edits. If you undo your own changes while Downright is reading an external edit, a clean buffer can reload it.

## 1.0.31 · Fixed

A new rewrite still needs review when it replaces earlier text of the same length. Review suggestions leave duplicated passages alone when they cannot tell which copy you meant.

## 1.0.31 · Fixed

Find refreshes when you change between composed and decomposed Unicode spellings in a regular expression.

## 1.0.31 · Fixed

Moving, adding or realigning table columns keeps quoted tables intact. Column edits preserve the spaces after closing pipes.

## 1.0.31 · Fixed

Smart Paste makes a working link when the selected text ends in a backslash.

## 1.0.31 · Fixed

The notice about changes made outside Downright no longer hides under the toolbar.

## 1.0.31 · Fixed

The update window's icon no longer sits under the close button.

## 1.0.31 · Fixed

The inspector's empty pages say what belongs there instead of showing a blank list, and panel names no longer appear twice.

## 1.0.31 · Fixed

Search results show file names as written and keep the matched word readable.

## 1.0.31 · Fixed

Replace All leaves the document alone if a regular expression search stops early. Replace picks the same match while Find is still running, and clearing Workspace Search clears old results immediately.

## 1.0.31 · Fixed

Undo and redo keep your reading line when text above it is added or removed, in both split panes.

## 1.0.31 · Fixed

When an open file is moved or deleted, the bar offers Save a Copy… and Recreate File in place of buttons that did nothing.

## 1.0.31 · Fixed

Toggle Light/Dark Theme keeps the light and dark themes you picked, and picking a theme shows it when Downright isn't following the system.

## 1.0.31 · Fixed

Hovering the section rail shows its preview at every text size and window width. It used to show nothing when the margin was narrow.

## 1.0.31 · Fixed

Workspace search no longer says "No matches" before you type.

## 1.0.31 · Fixed

The Command Palette's search icon lines up with its text.

## 1.0.31 · Fixed

Tables show a new line where a cell contains <br>, and every line stays visible. HTML exports keep the line breaks too.

## 1.0.31 · Fixed

Reader Profiles keep their width, type size, and motion settings when you switch themes, change appearance, or reopen a document.

## 1.0.31 · Fixed

Reader Profiles opens on the first click after closing. Its form scrolls in short windows so you can reach every control.

## 1.0.31 · Fixed

Reader profiles appear in or disappear from the picker only after the change saves.

## 1.0.31 · Fixed

Saving or deleting a reader profile keeps changes made in other windows.

## 1.0.31 · Fixed

When another process asks Downright to quit, choosing Save lets slow drives finish writing your edits.

## 1.0.31 · Fixed

Update Now appears when the update is ready to start. Restart to Update still works after you cancel the quit or close the retry panel.

## 1.0.31 · Fixed

Tasks, History, Profiles, and Document are available as soon as you open the inspector, which resizes to fit the selected tab. The Document tab starts with the outline.

## 1.0.31 · Fixed

Floating panels are easier to read over document text in light and dark appearances.

## 1.0.31 · Fixed

Scrolling is steadier: switching modes, themes, text size, zoom, folds, and images loading keep the line you were reading. Resizing the window no longer rebuilds the whole document on every step of the drag, and undo no longer jumps to the caret.

## 1.0.31 · Fixed

A complicated regular expression in Find can no longer freeze the app. A search that takes too long stops and says so, in Find, in sibling files, and in the workspace. Replace All won't act on a partial search.

## 1.0.31 · Fixed

Find searches in the background while you type.

## 1.0.31 · Fixed

If Downright can't read your settings or reader profiles, it keeps the original under a .bad backup name when possible. If it can't make a backup, it leaves the file alone. Once the file is accessible, reopen Downright or the reader profile picker to load it and resume saving.

## 1.0.31 · Fixed

If your recent files, saved windows, or a document's reading position can't be read, Downright keeps the original under a .bad backup name. Turning on Open agent edits in Downright never replaces a Claude Code settings file it can't read.

## 1.0.31 · Fixed

Document Health and Compatibility refresh their findings if you edit the document before applying a fix. Both panels report how many fixes they applied. Tidy also checks that its proposed edits match the current text.

## 1.0.31 · Fixed

Copy Section includes your latest edits and keeps your clipboard intact if the section disappeared. Copying and bold or italic wrapping also use your latest edits.

## 1.0.31 · Fixed

Saving or opening a code block, or copying a section as rich text, right after typing includes what you just typed.

## 1.0.31 · Fixed

Pasted rich text ending in a stray < no longer hangs, and a file with hundreds of nested quotes or lists opens instead of crashing.

## 1.0.31 · Fixed

Large Mermaid diagrams render at a lower resolution when needed. Diagrams that can't be drawn safely still show their source.

## 1.0.31 · Fixed

Compare and History say when a file couldn't be read instead of showing a blank side that looks like an empty document.

## 1.0.31 · Fixed

Themes reload after the Themes folder is moved and restored.

## 1.0.31 · Fixed

The update window shows more of what's new, and its "up to date" message is readable.

## 1.0.31 · Fixed

With VoiceOver on, the Document and Source buttons no longer report a failure.

## 1.0.30 · Fixed

Typing with Find open updates the matches in place. After you close Find, ⌘G still takes you to the next match.

## 1.0.30 · Fixed

Scrolling just after typing keeps the line you scrolled to while the document finishes updating.

## 1.0.30 · Fixed

Find in Selection uses the text you selected in the active pane. Replace All stays within that selection.

## 1.0.30 · Fixed

Each split pane keeps its own selection and reading position when another app edits the file. Closing the split keeps your place in the active pane.

## 1.0.30 · Fixed

Discarding edits after a split-pane Replace All restores the saved text without crashing.

## 1.0.30 · Fixed

When another app saves the same text, Downright treats it as saved. Undo still works and prompts you to save if you close with earlier text.

## 1.0.30 · Fixed

Downright shows a warning if it can’t read an external change. Your edits and any pending conflict stay available while it waits for a readable version.

## 1.0.30 · Fixed

Tidy refreshes a preview that changed while you were reviewing it. Table edits apply in one undo step when you click Done. Cancel discards the draft.

## 1.0.30 · Fixed

Workspace search opens the correct word and line in UTF-16 files and files with mixed line endings.

## 1.0.30 · Fixed

An animated image you started keeps playing when you edit elsewhere in the document.

## 1.0.28 · Added

Simplified Chinese (zh-Hans) localization for the macOS app and Quick Look preview extension, including menus, settings, panels, alerts, and bilingual Command Palette search. Downright follows the macOS language by default and adds an explicit language selector in Settings → General → Language.

## 1.0.28 · Added

Thanks to [@DHKun](https://github.com/DHKun) for the translation and localization work.

## 1.0.27 · Fixed

The Downright disk image is now signed so macOS can verify the download itself.

## 1.0.26 · Fixed

Local photos with rotation metadata keep the correct proportions in the document.

## 1.0.25 · Fixed

Display math written across line breaks in a table cell, as $$ <br> … <br> $$, is typeset instead of showing its LaTeX and the <br> tags. Only a cell holding exactly one such formula changes.

## 1.0.25 · Fixed

\underbrace{…}_{…} draws a brace under its expression with the label centred below it, instead of the "Formula could not be typeset" box.

## 1.0.25 · Fixed

The Front Matter editor keeps the Add Field controls on separate rows in short windows. The field list scrolls to make room.

## 1.0.25 · Fixed

Block math stays sharp on Retina displays instead of drawing at half resolution.

## 1.0.25 · Fixed

Tables and diagrams show their Markdown when you click or arrow into them. When the caret leaves a table, diagram, image or front matter, it returns to its rendered form immediately, including after switching back from Source Focus. Clicking an image opens it. Option-clicking reveals its Markdown. ([#68](https://github.com/ezzy1630/Downright/issues/68))

## 1.0.25 · Fixed

Math inside table cells is typeset like math in a paragraph, in both the column and the stacked table layouts, instead of showing its LaTeX. Rows and columns size to the formula. A formula Downright can't typeset still shows its LaTeX, and so does a formula in a column heading when a narrow table shows its headings as field labels.

## 1.0.24 · Added

Choose any installed font for document text and headings in Settings → Typography → Font family. "Preset Default" keeps the Reading (New York) or Working (SF Pro Text) font, and code keeps its own monospace font. If a font you chose is later removed, documents go back to the preset's font, and HTML export uses your chosen font too. ([#61](https://github.com/ezzy1630/Downright/issues/61))

## 1.0.24 · Added

Pressing Return at the end of a bulleted, numbered, or task item starts the next item. Return on an empty item ends the list or moves it up a level.

## 1.0.24 · Fixed

In a narrow Quick Look window, the heading preview no longer covers the document map beside it, so every heading stays reachable. ([#62](https://github.com/ezzy1630/Downright/issues/62))

## 1.0.24 · Fixed

Quick Look opens empty files, shows images stored next to the document, responds to the arrow keys right away, names the right heading when you hover the map, and recolors the map when you switch between light and dark. Very large files no longer show broken characters where the preview stops, and the metadata card no longer offers an Edit button that can't work there.

## 1.0.24 · Fixed

Finder thumbnails show a document's opening text instead of a badge.

## 1.0.24 · Fixed

Clicking a display formula, including one right after a heading, reveals its LaTeX and keeps it visible while you select it, so you can select and edit the source again. Double-click selects the LaTeX and triple-click its line. Multiline and inline formulas work the same way. ([#63](https://github.com/ezzy1630/Downright/issues/63))

## 1.0.24 · Fixed

Copying or cutting formatted text no longer picks up stray Markdown markers, and pasting it back no longer doubles them.

## 1.0.24 · Fixed

Double-clicking a bold or italic word selects the word instead of a formatting marker. In Document mode, Option-double-click selects a word inside a link.

## 1.0.24 · Fixed

Tables stay visible after you undo an edit above them.

## 1.0.24 · Fixed

Copy Code appears when you hover either end of a code block, including after you scroll past its top.

## 1.0.24 · Fixed

Selecting a heading's # and typing replaces it as expected, multi-line pastes stay inside a focused source block, you can click and type on the last line of an unfinished code block, Copy Code keeps lines that only look like fences, and a code block that starts on a list item's line is recognized.

## 1.0.24 · Fixed

Keep Mine saves the text you see, even after Undo returned it to the saved version. If another change lands on disk before Keep Mine finishes, Downright keeps that change and shows the conflict again instead of overwriting it.

## 1.0.24 · Fixed

Recreate File no longer overwrites a version that arrives while you're recovering a damaged file.

## 1.0.24 · Fixed

Checking off a task, or adding or moving one in the Task panel, no longer saves the document's other unsaved edits along with it. In a document with unsaved changes, the task change waits for your next save like any other edit; in a saved document it still saves right away.

## 1.0.24 · Fixed

Choosing Discard when you follow a link away from unsaved changes now drops those changes, even if the linked document opens in another tab.

## 1.0.24 · Fixed

Go to Line lands on the right line in files with mixed line endings, and Source mode keeps each line on its own numbered row in those files.

## 1.0.24 · Fixed

Switching from Document to Source and back without scrolling returns to exactly the same place instead of shifting by part of a line.

## 1.0.24 · Fixed

Clicking a link to a document that's already open switches to its tab or window instead of opening a second copy of the same file.

## 1.0.24 · Fixed

down --line, --review, and --edit now work when Downright is already running, instead of opening the file at the top. If you pass more files than fit in one request, down says so instead of silently opening nothing.

## 1.0.24 · Fixed

Code is set in SF Mono as designed. On Macs where SF Mono isn't installed as a separate font, code had fallen back to Menlo and Settings listed SF Mono as "not available".

## 1.0.24 · Fixed

VoiceOver reads the name of every popup menu in Settings.

## 1.0.24 · Fixed

down export no longer crashes on an image link without a file path, and down watch reports changes only for the files and folders you name, including folders reached through a symlink.

## 1.0.24 · Fixed

When an update has downloaded in the background, resting the pointer on the title bar's "Update Now" button shows that update's release notes instead of "No release notes for this build." The fix takes effect for updates offered after you install this version.

## 1.0.23 · Fixed

Permission prompts, such as "Read a file from outside this document's folder?", respond to clicks again. Clicks inside the floating Tasks, History, and Document panels no longer land beside the button you pressed. In a short window the prompt keeps every choice visible and separate, scrolling its explanation instead of squeezing the buttons together, and long file names are shortened in the middle so their extension stays readable. ([#56](https://github.com/ezzy1630/Downright/issues/56))

## 1.0.23 · Fixed

Math renders more of the LaTeX written for KaTeX, MathJax, Typora, and Obsidian instead of showing the formula's source. Newly supported: \dfrac, \tfrac, \cfrac, \operatorname, \boldsymbol, \not=, \iint, \big(, \middle|, \tag{1}, \label, and \&; align, align*, equation, gather*, gathered, multline, array, and smallmatrix blocks; and symbols such as \leqslant, \implies, \therefore, \varnothing, and \checkmark. Chinese, Japanese, and Korean text inside \text{} now appears instead of disappearing, as do typed symbols such as α and ≤. ([#55](https://github.com/ezzy1630/Downright/issues/55))

## 1.0.22 · Fixed

Completed image loads now refresh the visible text surface, replacing stuck loading placeholders. Documents with many local images load pictures when they are visible instead of during offscreen layout. Hovering no longer starts repeated loads that can evict the visible picture. Image dimensions survive pixel-cache eviction, and the cache accounts for downsampled pixels correctly. Adjacent image-only lines keep independent image fragments. Unreadable local pictures settle on a missing-image message.

## 1.0.21 · Added

A one-time GitHub star suggestion after five document opens and ten minutes of foreground reading. It waits for idle input, leaves editing focus alone, and keeps eligibility and dismissal state entirely on your Mac.

## 1.0.21 · Added

Local PlantUML rendering for plantuml and puml code fences in the Mac app, alongside existing Mermaid diagrams. No Java installation, WebView, or diagram server is required. Source Focus keeps the original diagram text editable. External includes and downloaded libraries stay disabled; Finder previews retain PlantUML fences as code.

## 1.0.21 · Fixed

Code block backgrounds no longer cover text selection. Selected text uses a contrasting foreground so syntax colours cannot disappear into the highlight.

## 1.0.21 · Fixed

Theme changes during an edit wait for the current parse, preventing a crash from applying the previous document revision's ranges to the new text.

## 1.0.21 · Maintenance

Updated Sparkle to 2.10.1 across SwiftPM, Xcode, and release signing tools, with a consistency check that prevents partial dependency updates.

## 1.0.21 · Maintenance

Updated the pinned GitHub Actions cache and artifact upload actions.

## 1.0.21 · Maintenance

Shared release validation now runs source budgets, native acceptance, and updater acceptance concurrently and requires all three before publication. Added retained diagnostics, explicit skipped coverage, and fixed-seed source and editing checks.

## 1.0.20 · Fixed

Editing and deleting words in document mode preserve the reading position and caret alignment, including in large documents. Stale queued repairs no longer override newer edits or selections, and repeated scroll repairs no longer accumulate fractional position errors.

## 1.0.20 · Fixed

Deferred layout repairs during typing restore the reading position before drawing, avoiding a forced repaint of the intermediate viewport.

## 1.0.19 · Fixed

Editing and deleting words in document mode preserve the visible reading position, including in large documents. Queued layout repairs no longer restore stale positions after a newer edit or selection.

## 1.0.19 · Fixed

Scrolling keeps visible text aligned with caret placement and word deletion.

## 1.0.18 · Added

Inline Markdown images and linked HTML badge rows in the Mac reader. Remote images load only after View → Load Remote Images grants the current document; animated images start paused with Play/Pause controls.

## 1.0.18 · Added

Full width and finite 60-120 character reading measures, carried through reader profiles, HTML export, and Quick Look previews.

## 1.0.18 · Changed

Faster parsing, diffing, syntax highlighting, and decoration. An initial Apple M4 release snapshot improved ten pipeline cases by 30-72%; later conservative comparisons exceeded 25% in seven cases, so that percentage goal is not consistently certified across all ten. [Measurements and limits](https://github.com/ezzy1630/Downright/blob/main/Docs/PERFORMANCE.md#release-pipeline-comparison-2026-10-27) include raw runs and distinguish source-edit timing from visible rendering.

## 1.0.18 · Changed

Lower large-document allocation and layout costs, including compact parsed spans, lazy paragraph presentation, bounded task-panel layers, and shorter lifetimes for parser and mode-transition buffers. The below-150-MB interactive session target remains uncertified; the latest 126.2 MB result covers opening the stress document only.

## 1.0.18 · Fixed

List ornaments retain their marker and interaction metadata after editing continuation paragraphs and undoing the edit, including nested callouts.

## 1.0.18 · Fixed

Source presentation keeps the text view wide enough for its text container.

## 1.0.18 · Fixed

Clicking rendered links works with hidden Markdown syntax, including links on the first line and in later paragraphs.

## 1.0.18 · Fixed

Split panes retain the current document’s remote-image permission. Opening a different file revokes permission without rebuilding stale image ranges.

## 1.0.18 · Maintenance

CI reuses compatible build graphs while retaining source tests, release performance budgets, and packaged-app checks. Automatic CI runs on main; feature branches can run it manually.

## 1.0.17 · Added

Choose what happens when the last document closes in Settings → General → When the last document closes: Show start window, Quit Downright, or Do nothing. Show start window remains the default. ([#42](https://github.com/ezzy1630/Downright/issues/42))

## 1.0.17 · Changed

Reading width follows your choice. Settings → Typography → Measure (characters) now supports 60-110 characters, including reader profiles and HTML export. The default stays at 70; narrow windows fit the column to the available space without overriding the saved setting. ([#41](https://github.com/ezzy1630/Downright/issues/41))

## 1.0.17 · Changed

Faster parsing of long Unicode-heavy lines and outline searches, with lower memory use for large documents. Hidden syntax and split panes materialize layout as needed. [Performance measurements and remaining limits](https://github.com/ezzy1630/Downright/blob/main/Docs/PERFORMANCE.md) distinguish source-edit timing from whole-app rendering and peak memory.

## 1.0.17 · Fixed

Local Markdown links open inside Downright. Sibling paths, encoded filenames, and heading fragments resolve correctly. Back/Forward restores the document and reading position, and failed or cancelled opens leave history unchanged. ([#43](https://github.com/ezzy1630/Downright/issues/43))

## 1.0.17 · Fixed

Deleting an accidental edit clears the save prompt. Returning to the exact saved text by editing or undo clears the edited state without saving. Pending external-file conflicts are still protected.

## 1.0.17 · Fixed

Blank document and split-pane rendering on macOS 26, split reopening and saved split-state restoration, and reading-position jumps during navigation and resizing.

## 1.0.17 · Fixed

Find Next keeps moving through matches after the Find bar closes and refreshes its results when the text changes.

## 1.0.17 · Fixed

Autosave waits for an idle period after the latest edit. Discard keeps implicit saves suppressed until a fresh edit, including after a cancelled quit.

## 1.0.17 · Fixed

Exact-artifact installation reports staging failures and preserves the previous app if the replacement cannot complete.

## 1.0.17 · Maintenance

Updated Sparkle to 2.10.0 with matching build and release-tool pins.

## 1.0.0 · Added

Live editing with byte-for-byte file fidelity (§3.1): read → parse → write round-trips a document exactly, including CRLF/CR line endings, BOM, UTF-16/32, and mixed endings; nothing is normalised that cannot be faithfully restored.

## 1.0.0 · Added

Structural zoom, document outline, reader profiles, and a density rail.

## 1.0.0 · Added

Inline rendering for math (LaTeX), mermaid diagrams, callouts, tables, task lists, wikilinks, and file/path tokens with resolution.

## 1.0.0 · Added

Themes: built-in light/dark palettes plus VS Code / Shiki theme import, and a custom theme store.

## 1.0.0 · Added

No-mutation decoration engine: keystroke → updated render at a budgeted p95 of 8 ms on a 5k-line document (§12), measured by drbench.

## 1.0.0 · Added

Local AI assistance (optional, on-device) with sibling-document scanning, change tracking, and an external-edit conflict bar.

## 1.0.0 · Added

Session restore with per-document state (mode, zoom, fold, scroll, sidebar), native tabs, jump history, command palette, keybindings, and vim keys.

## 1.0.0 · Added

Quick Look preview and Finder thumbnails for Markdown documents.

## 1.0.0 · Added

down CLI for rendering and editing from the terminal, plus the reusable MarkdownCore and MarkdownRender packages.

## 1.0.0 · Added

Front matter editor, table editor, document health checks, tidy pass, smart paste, review sidecars, asset doctor, and diagnostics.

## 1.0.0 · Added

Plain-text fallback: files are opened and rendered; nothing is ever evaluated (.mdx/.qmd executable chunks are rendered as text).

## 1.0.0 · Added

Regression probes locking the mermaid text orientation against the library's known-good render path (MermaidOrientationProbeTests, GeometryProbeTests).

## 1.0.0 · Added

Sparkle 2.9.5 auto-update with a fully custom UI: update pills in document titlebars and the start window, a nonmodal release-notes panel rendered through the app's own MarkdownTextView, and a fully unit-tested update state machine. Dev/ad-hoc bundles omit the Sparkle Info.plist block and ship with the updater disabled; only signed production bundles check for updates.

## 1.0.0 · Added

Signed + notarized release pipeline (.github/workflows/release.yml): Developer ID signing of every nested executable individually (never --deep), notarization, stapling, Sparkle-signed appcast with delta updates, GitHub Release, and GitHub Pages deployment.

## 1.0.0 · Added

Manual release path, scripted: Scripts/sign-and-notarize.sh signs, notarizes, and staples by hand; Scripts/make-dmg.sh packages a drag-install DMG. Scripts/verify-bundle.sh holds both pipelines to one layout contract.

## 1.0.0 · Added

One canonical version source: Config/version.env, verified by Scripts/sync-versions.sh in check.sh and gated in the release workflow.

## 1.0.0 · Added

Privacy manifests (PrivacyInfo.xcprivacy) for the app, Quick Look, and thumbnail bundles declaring the required-reason APIs in use (UserDefaults, file timestamps). No data is collected and nothing tracks.

## 1.0.0 · Added

Quick Look and Finder thumbnails now cover .mdx / .mdc / .qmd / .rmd - the exported com.ezzy.downright.markdown UTI is declared in both extension bundles.

## 1.0.0 · Added

CI gates the §12 performance budget: ci.yml runs drbench in release with budgets enforced (RUN_DRBENCH=1).

## 1.0.0 · Changed

The Tasks panel comes out of the ring that opens it. The panel unfurls downward from the top edge - scaled from its own top, so it grows *away* from the toolbar control rather than out of its middle - and folds back up as the pane gives its width to the document, instead of blinking out of existence. The ring's press belongs to the circle now: the glyph has its own layer, so it compresses and springs back while the plate underneath holds still, and the release wave carries further on the same clock the panel unfurls on.

## 1.0.0 · Changed

The titlebar proxy is a real document proxy. It wears the file's own icon instead of a generic doc.text symbol, and dragging it hands the file to Finder, Mail, or anything else under the pointer.

## 1.0.0 · Changed

The inspector header only carries a section switcher when there is something to switch to. A lone panel gets a slim title-plus-close row instead of a one-segment tab strip; the Search/Tasks/History/Inspector segments appear once a second surface actually opens. Hovering the task panel's section bar no longer swaps the tally for the same sentence about a section - the meter holds still; a click still scrolls. The Tasks toolbar ring presses with its own shape now: the glyph dips, springs back with an overshoot, and emits one quiet accent ping as the panel's content rises in. (Superseded above: the press now lives on the glyph's own layer.) The density rail's marks sit closer together (7-11pt pitch, from 8-13) with the stack ceiling raised to match, so a tall window keeps the same cluster share.

## 1.0.0 · Changed

The Tasks panel is rebuilt around the plan, not the checkboxes. The old header (percent figure, count caption, progress bar, All/Open filter) is replaced by a section-map progress bar - one segment per heading, sized by task count, filled by completion, clickable to jump to a section - with the tally riding at the bar's trailing end. The list answers "what's next" by ordering, not by a duplicate hero card: it is open-first, so the next task is simply the first row, and finished work collapses into a per-section "N completed" pile instead of a wall of struck-through rows. Completion itself is a moment - haptic, drawn check, strike sweep, then the row slides into the pile - followed by an Undo pill, because a tick that writes the file immediately deserves an equally immediate way back. The panel is two-way: quick-add rows (or ⌘N) insert - [ ] … into the right section of the source, and drag reorder moves a task among its siblings with its nested children riding along, both as plain undoable source edits (Restructure.insertTask / moveTask). Section headers carry their remaining count and fold; rows get a context menu (Jump to Source, Mark Complete, Copy Task, Copy Status Report as ready-to-paste Markdown); and Space / Return / ←→ work the whole list from the keyboard.

## 1.0.0 · Removed

The Contents / Outline navigator, and the leading sidebar it pinned into. The density rail already expands into the document's outline on hover, and the command palette already opens headings and files through its Quick Open providers - a third list of the same two things, reachable from a toolbar button, two View items and a Navigate item that all ran the same code, was the document's structure told three times. ⌘⇧K is the one way in. The window is now document-plus-inspector, and NavigationPanelView, OutlinePanelView, SiblingSidebarView, the .outlinePanel / .toggleSidebar / .outlineQuickOpen commands and the "Keep the sibling sidebar open" preference are gone with it.

## 1.0.0 · Fixed

Closing the find bar crashed the app. The exit animation removed the pill from its superview and *then* called removeArrangedSubview(_:). The first call already un-arranges the view, so the second raised out of -[NSStackView _removeView:animated:removeFromViewHierarchy:] and aborted the process - every single time ⌘F's bar was dismissed with motion enabled. Retirement is now ordered and idempotent, so a repeated Escape during the 0.16 s fade is harmless too (regression-pinned).

## 1.0.0 · Fixed

The page teleported out from under the caret while typing. Any parse commit that was not a local edit - a debounced second parse, an external change, a theme or measure change - restored the reading position by scrolling a source offset to .top, which parks that line at the container inset no matter where the reader actually had it. Every commit therefore shoved the page by the leftover fraction of a line plus the inset, and a queued scroll-repair could apply an anchor from several edits earlier. Viewport restores now keep the pixel gap between the viewport's top edge and the anchor line, a scroll repair can never resurrect a stale anchor, and a frame shrink pins the anchor across the clamp (regression-pinned).

## 1.0.0 · Fixed

The caret could land in the empty air above a fenced block. The fence lines are kept in the storage on purpose, but in Document mode their glyphs are suppressed - so a click in the block's top padding resolved to a character part-way along an invisible ``` `swift ```, leaving the caret blinking over nothing and the next keystroke editing a fence the reader could not see. A plain click on either chrome row now aims at the code.

## 1.0.0 · Fixed

The window never remembered its size. setFrameAutosaveName restores the saved frame the moment it is assigned, and the default content size ran unconditionally straight afterwards and threw it away - including for a window left in full screen.

## 1.0.0 · Fixed

A window could come back blank from the Dock or from full screen. TextKit 2 lays out against a viewport it is told about, and those transitions change the bounds without a scroll gesture. The document surface is now re-primed on de-miniaturise, on both full-screen transitions, and on a backing-property change.

## 1.0.0 · Fixed

Opening the Tasks panel shrank the whole window. The fit-to-content "card" the panel floated in was sized by a required Auto Layout height chain, and AppKit's constraint-driven window sizing (_changeWindowFrameFromConstraintsIfNecessary) resized the window frame to the card's height - the window collapsed to ~490pt and never grew back. The inspector is now a docked full-height column like every other panel, and the fit-to-content machinery is gone with the card.

## 1.0.0 · Fixed

The status bar rendered its format strings literally (\(prefix)Ln \(line), Col \(column)) - two escaped interpolations left over from a refactor now show real values again.

## 1.0.0 · Fixed

The History inspector's timestamp caption ran under the Restore button at the inspector's minimum width; it now truncates inside the timeline's track.

## 1.0.0 · Fixed

Math rendered only on the machine that built the app. SwiftMath reached its fonts through SwiftPM's generated Bundle.module, whose two candidates are the bundle *root* (where codesign forbids resources) and an absolute path inside the build directory - so a shipped bundle found neither and the accessor called fatalError, taking the whole Quick Look preview down with the first formula. SwiftMath 1.7.3 is now vendored at Vendor/SwiftMath with a three-line patch that resolves the fonts from the layouts we actually ship (Vendor/SwiftMath/PATCHES.md). MathFontBundle still guards every call as defence in depth, and Scripts/verify-bundle.sh now asserts the fonts in the host app as well as in each .appex.

## 1.0.0 · Fixed

An implicit save could silently clobber a newer on-disk version after an external edit (occlusion autosave, quit, checkbox toggle): saves are now refused until the user resolves the conflict, and only an explicit "keep mine" decision writes over the file.

## 1.0.0 · Fixed

FSEvents retransmissions of the same external write were reported repeatedly while an external write racing a save could be swallowed; both cases are now handled by the suppression window logic in FileWatcher.

## 1.0.0 · Fixed

Clicking the Tasks toolbar button crashed the app. TaskWorklist trusted each task's headingIndex as a live subscript into headings, but the panel rebuilds on every keystroke and can pair a task array captured one parse earlier than the headings it arrives with - the out-of-range subscript was an Index out of range trap. An out-of-range heading now degrades to the "Document" section instead of taking the app down (regression-pinned).

## 1.0.0 · Fixed

An hourglass sliver haunted the task panel's section-map bar. A segment with nothing done gives its fill layer a zero-width frame, and Core Animation still rasterises a capsule corner radius on an empty layer - the two semicircles met as a tiny bowtie of accent colour in the gap between segments. Empty fills are now hidden outright in both bar implementations.

## 1.0.0 · Fixed

Clicking a link, footnote, task, or heading teleported the camera. Every in-document jump scrolled with position: .center, which recentres the page even when the target is already on screen - yanking whatever you were reading out from under the pointer. Navigation now uses .visible: a target already in view doesn't move the page at all, and an off-screen target gets the minimal scroll that brings it in. Back/Forward keep .center because they restore a *recorded* reading position.

## 1.0.0 · Fixed

Stray shading blocks beside and below code blocks. TextKit 2 composites each layout fragment as an independent, lazily-rendered surface, and the code block's closing fence claimed a tinted surface taller than its own band (to make room for its copy control) - a fill that reached past the block's edge and wasn't always painted over when the neighbouring fragment didn't redraw in the same pass. The band now paints exactly its own frame: header and footer round only their *outer* corners, the edges they share with code lines are square and butt flush, and the footer's copy control collapses to fit its thin band instead of forcing the fill to overhang (geometry regression-pinned).

Source commit: a37cbc72b0a4d3ede54432687f4b66d6c5d13c91
