## Open, Save, Exit
    :e {file}        Edit {file}
    gf               Goto file. Edit the file whose name is under or after the cursor
    :e!              Reload current file
    :w {file}        Write to {file}
    :wa              Write all open files
    :q               Quit Vim
    :q!, ZQ          Quit without writing
    :wq, ZZ          Write and exit
    :r [name]        Insert the file [name] below the cursor
    :r !{cmd}        Execute {cmd} and insert output below the cursor
    :!<cmd>          Execute {cmd}
    :pwd             Show current directory
    :cd [path]       Change directory, by default - to home
    :cd %:h          Set working directory to current file is in
    :cd -            Change the directory to the previous directory you visited
    set autochdir    Automaticaly change directory to current opening file
 
## Edit files via network
    :e <scp|ftp|sftp>://user@host//path/to/the/file.txt
    :help netrw-putty

## Motion commands
    hjkl        Moving cursor around
    0 | $       To begin/end of line
    ^           To first non-blank character of the line
    G           To end of file
    :<n>        Go to #n line
    { | }       Move backward/forward paragraph
    [[ | ]]     Move backward/forward section
    %           To jump between matching ([{}])

## Searching and Substituting (Replacing)
    /{pattern}           Search forward for {pattern}
    ?{pattern}           Search backward for {pattern}
    n | N                Next/previous matching
    /{pattern}\c         NOT case sensitive search
    /{pattern}\C         Case sensitive search
    :noh                 No highlight
    %s'old'new'g         Replace old with new, globally
    :[range]s/{pattern}/{string}/[gci] — Search and replace (in VISUAL mode – without [range] and in selected area)

    :vimgrep /regexp/ x:\SAMP_GUI\**\*.pm | :copen  Search in files and show list
    :%s/<\/\?\zs\(\a\+\)\ze[ >]/\L\1/g              Changing all tags to lowercase
    :%s/\(<[^>]*\)\@<=\<\(\a*\)\ze=['"]/\L\2/g      Changing tag attributes to lowercase
 
## Editing
    i | a            Insert/append before/after cursor
    I | A            Insert/append at the begin/end of the line
    o | O            Begin a new line below/above cursor
    r | R            Replace character/text
    cc               Delete line and begin editing
    J                Marge current and next lines
    u, :u[ndo]       Undo [count] changes
    CTR-R, :red[o]   Redo one change which was undone
    CTR+p | CTR+n    Autocomplete text (in edit mode)
    CTR+x+CTR+<N>    N - type of autocomplete, which we want
    CTR+r,=,<expr>   Insert <expr> (e.g. 5*2 - 3)
    ESC              To View mode
    . (dot)          Repeat last change (editing)

http://funix.ru/programs_utilities/vim-redaktirovanie-fajlov-osnovy-raboty.html 

## Deleting (any deletion go to clipboard), Copying and Moving Text
    DEL, x           Delete character under cursor
    [N]x             Delete N characters
    [N]dd            Delete N lines
    [N]yy, [N]Y      Yank (copy) N lines
    y12w             Yank 12 words after cursor
    <N,M>ya          Yank lines from N to M included
    p                Put the text from clipboard after cursor

## Selecting Text (Visual Mode)
    v + hjkl             Start Visual mode per character
    V                    Start Visual mode linewise.
    CTR + v, CTR + q     Vertical select

Highlight text you are interested in. Then, use some command on the text.

    ~   switch case
    gu  to low case
    gU  to upper case
    d   delete
    p   insert
    c   change
    y   yank (copy)
    >   shift right 
    <   shift left 
    !   filter through external command 
    =   filter through 'equalprg' option command 
    gq  format lines to 'textwidth' length 

## Work with help
http://vim.wikia.com/wiki/Learn_to_use_help

