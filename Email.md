To move all the URLs in the body text to the end of it, after a 'Links:' header, 
add a file `.vim/ftplugin/mail.vim` reading

```vim
if !empty(findfile('ftplugin/markdown/vim-md-link.vim', &rtp))
    runtime ftplugin/markdown/vim-md-link.vim
endif

if exists(':MdLinkConvertAll') != 2 | finish | endif

let b:md_link_heading = 'Links:'

command! -buffer -range=% -bar TagLinks silent keeppatterns <line1>,<line2>substitute#\v%(\[[^\]]+\]\(\s*)@<!\zs<https?://(%([a-zA-Z0-9-]+\.)+[a-zA-Z]{2,})\S+#[\1](\0)#giep
autocmd BufWrite <buffer>
            \ exe '1/^\s*$/,/^-- $\|^' .'\V'.escape(b:md_link_heading,'\').'\m' . '$/-1TagLinks'|
            \ call mdlink#ConvertAllLinks()|
            \ call MoveSignatureToEnd()

" needs to be :sourced only once per session.
silent! function MoveSignatureToEnd()
    mark `
    normal! gg

    " Find the line number of the signature line
    let dash_start = search('^-- ', 'nW')
    if dash_start == 0 | return | endif
    " Find the line number of the line reading ## Links
    let links_start = search('\V' . escape(b:md_link_heading, '\'), 'nW')
    if links_start == 0 | return | endif

    " Calculate the range of lines to move
    let move_start = dash_start
    let move_end = links_start - 1

    call append(line('$'), '')
    " If the range is valid, move the lines
    if move_start < move_end " && dash_start < links_start
        " Move lines after # Links to before --
        keepjumps execute move_start . ',' . move_end . 'move $'
    endif
    normal! g``

    " Find the last non-blank line starting from the end of the file
    let l:last_non_blank_line = prevnonblank(line('$'))
    " If the last line is a blank line, delete from the next of the last
    " non-blank line to the end of the file
    if l:last_non_blank_line < line('$')
        execute (l:last_non_blank_line + 1) . ',$delete'
    endif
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