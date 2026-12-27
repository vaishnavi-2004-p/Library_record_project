# C Library Management System

A terminal-based application written in C for handling everyday library tasks—keeping track of book stock, issuing and returning copies, calculating overdue fines, and saving everything to plain text files so nothing is lost between runs.

## What It Does

- **Book Inventory Management:** Add new books (with automatic ID assignment that fills the smallest unused ID), update existing details, remove books, or view the full catalog.
- **Search:** Look up records quickly by Book ID, title, or author name.
- **Borrowing & Returns:** Issue available books to users with auto-generated dates (`DD-MM-YYYY`) and a 7-day due window. When books come back, the program logs the return date and calculates any late fee in `Rs.`
- **Issued Log:** Print a summary table linking each issued record with the corresponding book title, borrower details, dates, and fine.
- **Persistent Storage:** Reads data from `books.txt` and `issues.txt` on startup and writes updates back using pipe-separated (`|`) lines.
- **Exit Confirmation:** Lets you choose whether to save changes before quitting, exit without saving, or return to the menu.

## Files Included

| File | Purpose |
| :--- | :--- |
| `library.c` | Main program loop, `Book` and `Issue` structs, global arrays, and menu display |
| `add.c` | Adds books and assigns the next available ID |
| `issue.c` | Handles lending books, stock decrement, and due date calculation (`time.h`) |
| `list.c` | Displays the formatted table of issued books |
| `load.c` | Reads saved records from `books.txt` and `issues.txt` at launch |
| `exit.c` | Exit prompt with save/discard/cancel options |
| `remove.c`, `update.c`, `search.c`, `return.c`, `show.c`, `save.c` | Remaining menu functions for editing, searching, returning, viewing, and saving |
| `books.txt` | Text file holding book inventory |
| `issues.txt` | Text file holding lending and return history |
| `makefile` | Build script to compile all `.c` files into `lms` |

## Building and Running

Compile with `make`:

```bash
make
./lms
