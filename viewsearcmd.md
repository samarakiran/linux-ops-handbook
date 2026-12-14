## Viewing, Searching & Text Processing
* **`cat <file>`:** Prints the entire content of a file directly to the terminal.
* **`less <file>`:** Opens large files in a scrollable viewer (`Shift+G` for bottom, `gg` for top, `/word` to search, `q` to quit).
* **`grep "<pattern>" <file>`:** Searches for lines matching a specific word or pattern inside files or piped output (`|`).
* **`find <path> -name "<file>"`:** Searches recursively through directories for files matching a name or wildcard (`user*`).
* **`nano <file>` / `vi <file>`:** Opens a terminal-based text editor to modify file contents (`Ctrl+X` then `Y` to save in `nano`).
* **`head -n <num> <file>`:** Displays the first `N` lines of a file (defaults to 10 lines).
* **`tail -n <num> <file>`:** Displays the last `N` lines of a file (defaults to 10 lines).
* **`sort <file>`:** Sorts lines in a text file alphabetically (`sort -r` for reverse order).
* **`uniq`:** Filters out adjacent duplicate lines, typically paired with `sort` (`sort file | uniq`).
* **`diff <file1> <file2>`:** Compares two files line by line and highlights differences.
* **`cut -c 1-3 <file>`:** Extracts specific character ranges or columns from each line of a file.
* **`awk -F',' '{print $4}' <file>`:** Scans and processes structured text by columns using a specified delimiter (e.g., `,`).
* **`sed 's/old/new/g' <file>`:** Stream editor that finds and replaces text patterns across a file.
