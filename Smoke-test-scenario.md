> :bulb: Got some idea to make this test cover common error cases without adding many more steps? Contribute to this page!

# Text editor test

1. Go to `demo/scroll.html`
1. Click on cell A1 (*A1 is selected*)
1. Press <kbd>ENTER</kbd> (*text editor appears in A1, with text "A1"*)
1. Press backspace twice (*text editor is empty*)
1. Type `test` (*"test" appears in text editor*)
1. Press <kbd>ENTER</kbd> (*editor closes; table rerenders with "test" text in A1; A2 is selected*)
1. Press arrow up (*cell A1 is selected*)
1. Press <kbd>q</kbd> (*text editor appears in A1, with text "q"*)
1. Type `az` (*"qaz" appears in text editor*)
1. Press <kbd>ESC</kbd> (*editor closes; table rerenders with "test" text in A1; A1 is selected*)

# Text editor test on scrolled overlay

1. Go to `demo/scroll.html`
1. Scroll to the last column with horizontal scrollbar
1. Scroll to the last row with vertical scrollbar
1. Double click on cell E999 (*text editor appears in desired position*)
1. Double click on fixed row cell E2 (*text editor appears in desired position*)
1. Double click on fixed column cell B999 (*text editor appears in desired position*)
1. Double click on fixed corner cell B2 (*text editor appears in desired position*)
1. Press <kbd>ESC</kbd> (*editor closes; B2 is selected*)

# Text editor on scrolled overlay (window scroll)
1. Go to `demo/scroll_window.html`
1. Resize window so that you need to scroll vertically and horizontally to see the cell R100
1. Scroll using scrollbars to see cell R100
1. Double click on cell R100 (*text editor appears in desired position*)
1. Double click on fixed row cell R2 (*text editor appears in desired position*)
1. Double click on fixed column cell B100 (*text editor appears in desired position*)
1. Double click on fixed corner cell B2 (*text editor appears in desired position*)
1. Press <kbd>ESC</kbd> (*editor closes; B2 is selected*)

# Plugins test
1. Go to `demo/column_resize.html` and make sure that **Row & Column resize** works, also after table is scrolled vertically and horizontally
2. Go to `demo/column_move.html` and make sure that **Row & Column move** works, also after table is scrolled vertically and horizontally
3. Go to `demo/merge_cells.html` and make sure that **Merged cells** render correctly when scrolling slowly to far column (P1) and far row (A20).

# Copy/Paste test
1. Go to http://docs.handsontable.com/demo-context-menu.html#page-copy-paste
2. Select cells `(0,0)` (*empty cell*) to `(2,2)` (*11*).
3. Press <kbd>Ctrl/Cmd + C</kbd>
4. Select cell `(3,3)` and press <kbd>Ctrl/Cmd + V</kbd> (*Copied values are pasted into cells with `(3,3)` as the top-left corner*)

# Cut/Paste test
1. Go to http://docs.handsontable.com/demo-context-menu.html#page-copy-paste
2. Select cells `(0,0)` (*empty cell*) to `(2,2)` (*11*).
3. Press <kbd>Ctrl/Cmd + X</kbd> (*selected cells' content is erased*)
4. Select cell `(3,3)` and press <kbd>Ctrl/Cmd + V</kbd> (*Cut values are pasted into cells with `(3,3)` as the top-left corner*)