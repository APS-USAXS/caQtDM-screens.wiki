# Frequently Asked Questions (FAQ)

1. What outermost widget should be used to build screens for *caQtDM*?

    Start with the *QMainWindow* widget.  This is what the
    *adl2ui* tool uses.  It has been found that embedding screens that embed screens
    each of which starting with *QMainWindow* will not always resize properly.
    When using *QMainWindow*, remember to delete the menu bar and status bar
    that are always provided as defaults.

    Qt programmers often use *QFrame*, *QWidget*, or *QDialog*
    as the outermost widget.  These will work as well with *caQtDM* 
    but the contents may not be resized as expected.

2. Which layout should be used?

    Place each widget.
    Specify the geometry (x, y, width, height) of each widget.
    Use the graphical tools to change the geometry or specify
    numerical values in the *geometry* property editor.

    While Qt has many tools to help with widget placement within a frame 
    (the various layouts), we will ignore the layouts and place these widgets 
    on specified X & Y coordinates with specified width and height.
    
    We recommend placing each widget because the MEDM widgets in synApps
    were created by placing each widget.  MEDM did not have any layouts.

    Consider using either Grid or Form layouts for alignment of arrays.

3. Can the various *caQtDM* widgets be tested in *Qt Designer*'s preview mode?

    No.  The underlying EPICS PV connection support is not provided to *Qt Designer*.
    
    In *Qt Designer*, the preview mode is useful to check for general layout.

4. My screens don't expand in Qt designer preview mode. Is this a problem?

      That's okay. CaQtDM has a special rule to expand all widgets in the screen proportionally. Qt designer doesn't have this rule. 