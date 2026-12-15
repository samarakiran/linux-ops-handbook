# Vi / Vim Editor — Quick One-Line Notes

## Opening, Saving & Exiting
* **`vim <filename>`:** Opens an existing file or creates a new file inside the Vim editor (`Vi Improved`) [00:01:30].
* **`i`:** Switches from Command mode to Insert mode so you can type and edit text [00:01:52].
* **`Esc`:** Exits Insert or Visual mode and returns to Command mode [00:02:21].
* **`:wq`:** Writes (saves) changes to the file and quits Vim [00:02:30].
* **`:q!`:** Force-quits Vim immediately without saving any changes [00:03:24].
* **`:e!`:** Discards all unsaved changes and reloads the original file from disk [00:13:39].

## Navigation & Jumping
* **`Shift + G` (`G`):** Jumps directly to the last line (bottom) of the file [00:03:59].
* **`gg` (or `:1`):** Jumps directly to the first line (top) of the file [00:04:23].
* **`:<line_number>`:** Jumps directly to a specific line number (e.g., `:100` jumps to line 100) [00:20:09].

## Inserting & Character Editing
* **`o`:** Inserts a new blank line directly below the cursor and enters Insert mode [00:10:09].
* **`Shift + O` (`O`):** Inserts a new blank line directly above the cursor and enters Insert mode [00:10:35].
* **`Shift + I` (`I`):** Moves the cursor to the beginning of the current line and enters Insert mode [00:10:59].
* **`Shift + A` (`A`):** Moves the cursor to the end of the current line and enters Insert mode [00:11:15].
* **`x`:** Deletes the single character currently under the cursor [00:11:47].
* **`r<char>`:** Replaces the single character under the cursor with `<char>` without entering Insert mode [00:12:40].

## Cut, Copy, Paste & Undo/Redo
* **`dd`:** Cuts (deletes) the entire current line and stores it in the clipboard buffer [00:13:18].
* **`<N>dd`:** Cuts (deletes) `N` consecutive lines starting from the current line (e.g., `15dd` cuts 15 lines) [00:13:58].
* **`v` / `Shift + V`:** Enters Visual mode for character-by-character (`v`) or full-line (`Shift + V`) selection using arrow keys [00:16:36].
* **`y`:** Yanks (copies) the selected text or lines into the clipboard buffer [00:17:45].
* **`p` / `Shift + P`:** Pastes cut or yanked content below (`p`) or above (`Shift + P`) the current cursor line [00:15:28].
* **`u`:** Undoes the last change (`u` repeatedly reverts back to the oldest change) [00:08:54].
* **`Ctrl + r`:** Redoes a change that was just undone [00:09:40].

## Search & Replace
* **`/<word>`:** Searches forward (top to bottom) for `<word>` (`n` jumps to the next match) [00:04:59].
* **`?<word>`:** Searches backward (bottom to top) for `<word>` (`n` jumps to the next match) [00:05:57].
* **`*` / `#`:** Instantly searches forward (`*`) or backward (`#`) for the exact word currently under the cursor [00:06:51].
* **`:%s/old/new/g`:** Replaces every occurrence of `old` with `new` globally across the entire file [00:07:45].

## Display & Multi-File Operations
* **`:set nu` / `:set nonu`:** Temporarily displays (`set nu`) or hides (`set nonu`) line numbers in the editor [00:18:28].
* **`:syntax on` / `:syntax off`:** Enables or disables color syntax highlighting for code and scripts [00:19:40].
* **`vim -o <file1> <file2>`:** Opens multiple files simultaneously in horizontal split panes (`Ctrl + w` twice switches panes) [00:20:58].
* **`vim -d <file1> <file2>`:** Opens two files side-by-side in diff mode and highlights all line differences [00:22:51].
