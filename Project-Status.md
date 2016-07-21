# Project Status (as of 7/21/2016)

* working on 'edit window' functionality - basic editing features "working".  you can type in and do basic editing on typed-in text within the window.
* scroll bars, 'file open', and 'file save' not (yet) supported in 'edit window' (from main application)
* edit window uses 'virtual spaces' - cursor ANYWHERE, ending white space auto-trimmed from all lines
* multi-tab frame window interface appears to be working
* complete re-vamp of 'font set' vs 'font' for text display
* multi-byte character set support
* 'setlocale' attempts to correctly assign locale based on environment vars (also this assists with UTF8 handling)
* font set selection temporarily assigns a 'UTF8' capable locale, as needed, in order to ALWAYS support UTF8 (multi-byte) characters.

Additional things to be added:
* Dialog editor window based on 'child_frame' (part of application, not library)
* Pixmap editor window based on 'child_frame' (part of library)
* Toolbox popup windows
* Toolhelp popup windows driven by 'toolhelp notification' messages from core.
* Checkboxes for popup menus (UI callback returns 'checked' status)
* Dynamic popup menus (but without automatic hotkey processing), driven by UI callback response


(previous status, 6/18)
* working on implementing tabs in the frame window class.
* also working on the status bar
* continued effort cleaning up the documentation and making it easier to use
* fixes for 'paint' handling in Expose events
* dealing with performance issues in event handling (not very often)

I expect to have something that can display documents in tabs in the near future.  This will mostly be to test some of the basic functionality, such as scrolling within a 'child frame', as well as the behavior of tabs (focus, scrolling tabs, new tab, move/re-order tab).

Items to be considered:

* 'property' tabbed dialog boxes
* TUTORIALS in the documentation
* printer support via CUPS and/or LPR
* a sample 'project wizard'
