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
autocmd BufWrite <buffer>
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

    if dash_start < links_start
        " Move the links block before the signature block
        keepjumps call append(line('$'), '')
        keepjumps execute links_start . ',' . line('$') . 'move ' . (dash_start - 1)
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