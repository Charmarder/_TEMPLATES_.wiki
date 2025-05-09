## Vim Plugin Manager
### 1. Install [Vundle](https://github.com/VundleVim/Vundle.vim) on [Unix](http://github.com/VundleVim/Vundle.vim) and [Windows](https://github.com/VundleVim/Vundle.vim/wiki/Vundle-for-Windows):
```bash
# on Unix
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
# on Windows ($VIM - path where VIN is installed)
git clone https://github.com/VundleVim/Vundle.vim.git $VIM/vimfiles/bundle/Vundle.vim
```
### 2. Install [vim-plug](https://github.com/junegunn/vim-plug) on Unix and Windows:
```bash
# on Unix
curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
# on Windows ($VIM - path where VIN is installed)
curl -fLo $VIM/vimfiles/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

### Supported URIs
```vim
" Shorthand notation for GitHub; translates to https://github.com/junegunn/seoul256.vim.git
Plug 'junegunn/seoul256.vim'

" Any valid git URL is allowed
Plug 'https://github.com/junegunn/vim-easy-align.git'

" Unmanaged plugin (manually installed and updated)
Plug '~/my-prototype-plugin'
```

## Configuration file `.vimrc`
### Location of vim files
```vim
" Location of `.vimrc`
:echo $MYVIMRC
" Other useful commands
:version
:echo expand('~')
:echo $HOME
:echo $VIM
:echo $VIMRUNTIME

" Execute (apply) the current file you edit, e.g. `.vimrc`
:source %
```
### Debug commands
```vim
" Show value of any option
:set backupdir?
" Shows the value and where it was set (e.g. .vimrc, plugin, etc.)
:verbose set backupdir?
" Prints the current value of backupdir option as list
:echo split(&backupdir, ',')
" Copy output of 'verbose map <s-tab>' to system clipboard
:redir @+ | verbose map <s-tab> | redir END
:let @+ = execute('verbose map <s-tab>')
" to new buffer
:new | put =execute('verbose map <s-tab>')
```
### How to keep track of last used session, save and autoload it without any plugin?
```vim
" It will save and restore g:LAST_SESSION to viminfo file
set viminfo+=!  " save and restore global variables that start with an uppercase letter, and don't contain a lowercase letter
set sessionoptions=curdir,folds,help,tabpages,unix,winpos

" 📌 1. Update g:LAST_SESSION variable when loading any session/file
" autocmd SessionLoadPost * if v:this_session !=# '' && filereadable(v:this_session) | let g:LAST_SESSION = v:this_session | endif
autocmd BufReadPost * if v:this_session !=# '' && filereadable(v:this_session) | let g:LAST_SESSION = v:this_session | endif

" 💾 2. Update g:LAST_SESSION on exit Vim
autocmd VimLeavePre * if v:this_session !=# '' && filereadable(v:this_session) | 
  \   let g:LAST_SESSION = v:this_session |
"  If you need auto save: do it here or use plugin, e.g. Startify
"  \   execute 'mksession!' fnameescape(g:LAST_SESSION) | 
  \ endif

" 🚀 3. Automatically load the last session when running without arguments (feedkeys() for delay, analog timer_start(), but work in Vim < 8.0)
" 3.1. timer_start() version - for Vim 8.0+
autocmd VimEnter * call timer_start(10, {-> LoadLastSession()})
function! LoadLastSession()
  if argc() == 0 && exists('g:LAST_SESSION') && filereadable(g:LAST_SESSION)
    execute 'source' fnameescape(g:LAST_SESSION)
  endif
endfunction
" 3.2. feedkeys() version - universal
autocmd VimEnter * if argc() == 0 && exists('g:LAST_SESSION') && filereadable(g:LAST_SESSION) |
  \ call feedkeys(":so " . fnameescape(g:LAST_SESSION) . "\n", "n") | endif
```

# Commands Cheat Sheet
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
    :set autochdir   Automaticaly change directory to current opening file
 
## Edit files via network
    :e <scp|ftp|sftp>://user@host//path/to/the/file.txt
    :help netrw-putty

## Motion commands
    hjkl                 Moving cursor around
    <Ctrl-d> | <Ctrl-u>  Half page (screen) down/up
    <Ctrl-y> | <Ctrl-e>  One line up/down, without cursor position move
    0 | $                To begin/end of line
    ^                    To first non-blank character of the line
    w | b                One word to the right/left
    gg | G               To begin/end of file
    [N]G | :<N>          Go to #N line
    { | }                Move backward/forward paragraph
    [[ | ]]              Move backward/forward section
    %                    To jump between matching ([{}])

## Searching and Substituting (Replacing)
    /{pattern}           Search forward for {pattern}
    ?{pattern}           Search backward for {pattern}
    n | N                Next/previous matching
    /{pattern}\c         NOT case sensitive search
    /{pattern}\C         Case sensitive search
    :noh                 No highlight
    %s'old'new'g         Replace old with new, globally
    :[range]s/{pattern}/{string}/[gci] — Search and replace (in VISUAL mode without [range])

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
    [N]~ (tilde)     Switch low/upper case of N characters

http://funix.ru/programs_utilities/vim-redaktirovanie-fajlov-osnovy-raboty.html 

## Deleting, Copying and Moving Text
Any deletion copy to registers. 

    "{a-zA-Z0-9.%#:-"}  Use register {a-zA-Z0-9.%#:-"} for next delete, yank or put
    :reg[isters] {arg}  Display contents of numbered and named registers that are mentioned in {arg}
    DEL, x              Delete character under cursor
    [N]x                Delete N characters
    [N]dd               Delete N lines
    [N]yy, [N]Y         Yank (copy) N lines
    y12w                Yank 12 words after cursor
    <N,M>ya             Yank lines from N to M included
    p                   Put the text from clipboard after cursor

    "ayy                Yank line to register a
    "bdd                Cut line and put to register b
    "С2d                Cut 3 lines and append to the end of register C
 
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

## Indents
    [#]>                 shift selected right
    [#]<                 shift selected left
    [#]>>                shift line right
    [#]<<                shift line left
    :set tabstop=#       number of spaces to use for <Tab>
    :set shiftwidth=#    number of spaces to use for each step of (auto)indent
    :set [no]expandtab   replace <Tab> with spaces or not
    :retab               apply <Tab> setting for file (tabstop и expandtab)
 
## Work with Tabs (Tabs contain windows, only one Tab can be seen at a one time)
    :tabnew {file}       Open new tab and edit {file}
    :tabs                list of tabs
    :tabn, gt            next tab
    :tabp, gT            previous tab
    <n>gt                go to tab <n>
    :tabm [N]            move tab to last one or to after tab N
## Work with Winfows (each window show a view onto one buffer - ussually a file)
    Ctr+W, then
      n | s              split current area into two windows with the same buffer horizontally
      v                  split into two windows vertically
      с                  close window
      =                  set equil size of windows
      hjkl               navigating splits
## Work with buffers (some buffers can be hidden, a buffer can appear in more then one window)
    :ls                  show all buffers
    :bp | :bn            go to previous/next in buffer list
    :b [name]            switch to buffer (<TAB> for autocomplete)
    :bd                  delete current buffer, if last, vim close
    :bd [name]           delete buffer by name

http://vim.wikia.com/wiki/Buffers

## Folding
    zc                        close block
    zo                        open block
    zM                        close all blocks
    zR                        open all blocks
    za                        toggle
    zf                        see :set foldmethod=manual
    :set foldenable           on folding
    :set foldmethod=syntax    folds are defined by syntax highlighting
    :set foldmethod=indent    groups of lines with the same indent form a fold
    :set foldmethod=manual    select area with v and zf
    :set foldmethod=marker    use text markers to flag the start and end of folds
    :set foldmarker=begin,end define markers of block begin and end
     
    set foldmethod=marker 
    " Perl folding section 
    let perl_fold = 1 
    let perl_fold_blocks = 1 
    let perl_nofold_packages = 0 

## Marks
    ma                   set local mark a
    mB                   set global mark B
    `c                   go to local mark c
    y`a	                 yank text to unnamed buffer from cursor to position of mark a
    `0                   jump to position in last file edited (when exited Vim)
    :marks               list all the current marks

http://vim.wikia.com/wiki/Using_marks

## Spellchecking
    mkdir -p ~/.vim/spell
    cd ~/.vim/spell
    wget http://ftp.vim.org/vim/runtime/spell/ru.koi8-r.sug
    wget http://ftp.vim.org/vim/runtime/spell/ru.koi8-r.spl
    wget http://ftp.vim.org/vim/runtime/spell/en.ascii.sug
    wget http://ftp.vim.org/vim/runtime/spell/en.ascii.spl
     
    setlocal spell spelllang=ru,en   on spellchecking
    set spell!                       on/off spellchecking during work
    ]s                               go to next word with error
    [s                               go to previous word with error
    zg                               good word
    zw                               wrong word
    zG                               ignore word
 
## Working with encoding 
    e ++enc=<encoding name>         edit file in encoding
    w ++enc=<encoding name>         save file in new encoding
    set fileencodings=utf-8,koi8-r  automatically defined encodings by priority
    set fileformat=unix,dos         file end-of-line (<EOL>) formats

## Print
    :ha[rdcopy]                     print document
    :set printoptions=duplex:off    off two-sided printing
 
## Other 
    :set [no]number     off/on lines numeration
    :syntax <on|off>    on/off syntax highlighting
    :set [no]wrap       enable (by default) or disable word wrap
    :color <name>       select color schema (/usr/local/share/vim/vim72/colors/*.vim)
    :set [no]wildmenu   command-line autocompletion matches are shown just above command-line
    q:                  commands history
    Ctrl+G              number of current line, total number of lines in file and it name
    ga                  char information

## Work with help
http://vim.wikia.com/wiki/Learn_to_use_help

## See also
https://www.fprintf.net/vimCheatSheet.html

