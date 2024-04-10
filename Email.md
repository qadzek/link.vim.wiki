To move all the URLs in the body text to the end of it, after a 'Links:' header, 
add a file `.vim/ftplugin/mail.vim` reading

```vim
if !empty(findfile('ftplugin/markdown/vim-md-link.vim', &rtp))
    runtime ftplugin/markdown/vim-md-link.vim
endif

if exists(':MdLinkConvertAll') != 2 | finish | endif

let b:md_link_heading = 'Links:'
let s:body_range = '1/^\s*$/,/^-- $\|^' .'\V'.escape(b:md_link_heading,'\').'\m' . '$/-1'

command! -buffer -range=% -bar TagLinks silent keepjumps keeppatterns <line1>,<line2>substitute#\v%(\[[^\]]+\]\(\s*)@<!\zs<https?://(%([a-zA-Z0-9-]+\.)+[a-zA-Z]{2,})\S+#[\1](\0)#giep
autocmd vimrcFileTypeMail BufWrite <buffer>
            \ exe s:body_range . 'TagLinks'|
            \ exe s:body_range . 'call mdlink#ConvertRange()'|
            \ call MoveSignatureToEnd()

" needs to be :sourced only once per session.
silent! function! MoveSignatureToEnd()
    " Save the current cursor position
    let save_cursor = getpos(".")
    call cursor(1, 1)

    " Find the line number of the signature line
    let dash_start = search('^-- ', 'cnW')
    if dash_start == 0
        " Restore the cursor position before exiting if no signature is found
        call setpos('.', save_cursor)
        return
    endif

    " Find the line number of the link section header
    let links_start = search('\V' . escape(b:md_link_heading, '\'), 'nW')
    if links_start == 0
        " Restore the cursor position before exiting if no links section is found
        call setpos('.', save_cursor)
        return
    endif

    " Calculate the range of lines to move
    let move_start = dash_start
    let move_end = links_start - 1

    " Check if the signature block is before the links section and if there are lines to move
    if move_start < move_end && dash_start < links_start
        " Insert a new line at the end of the file to ensure space for moving
        " the signature block
        keepjumps call append(line('$'), '')
        " Move the signature block to the end of the file
        keepjumps execute move_start . ',' . move_end . 'move $'
        " Find the last non-blank line starting from the end of the file
        let last_non_blank_line = prevnonblank(line('$'))
        " Delete any trailing blank lines after the signature block
        if last_non_blank_line < line('$')
            keepjumps execute (last_non_blank_line + 1) . ',$delete _'
        endif
    endif

    " Restore the cursor position after the operations
    call setpos('.', save_cursor)
endfunction

if exists(':Alias') != 2 || exists('b:mail_aliases')
    finish
endif
let b:mail_aliases = 1

Alias -buffer -range lcr LinkConvertRange
Alias -buffer        lo  MdLinkOpen
Alias -buffer        lp  MdLinkPeek
Alias -buffer        lj  MdLinkJump
Alias -buffer        ldu MdLinkDeleteUnneededRefs
```