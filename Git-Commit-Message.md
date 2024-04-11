To move all the URLs in the body text to the end of it, after a 'Links:' header, 
add a file `.vim/ftplugin/gitcommit.vim` reading

```vim
if !empty(findfile('ftplugin/markdown/vim-md-link.vim', &rtp))
    runtime ftplugin/markdown/vim-md-link.vim
endif

if exists(':MdLinkConvertAll') != 2 | finish | endif

let b:md_link_heading = 'Links:'
let b:md_link_heading_before = '^#'
let s:body_range = '1,/' . b:md_link_heading_before.'\|\V\^'.escape(b:md_link_heading,'\') . '\$/-1'

command! -buffer -range=% -bar TagLinks silent keepjumps keeppatterns <line1>,<line2>substitute#\v%(\[[^\]]+\]\(\s*)@<!\zs<https?://(%([a-zA-Z0-9-]+\.)+[a-zA-Z]{2,})\S+#[\1](\0)#giep
command! -buffer -range=% LinkConvertRange
            \ <line1>,<line2>TagLinks |
            \ exe '<line1>,<line2>MdLinkConvertRange' |
            \ call PutLinksBeforeComments()
autocmd BufWrite <buffer> exe s:body_range..'LinkConvertRange'

" needs to be :sourced only once per session.
silent! function PutLinksBeforeComments()
    " Save the current cursor position
    let save_cursor = getpos(".")
    call cursor(1, 1)

    let hash_start = search('^#', 'nW')
    if hash_start == 0 ||
                \ getline(hash_start) ==? '\V' . escape(b:md_link_heading, '\')
        " Restore the cursor position before exiting if no signature is found
        call setpos('.', save_cursor)
        return
    endif

    let links_start = search('\V' . escape(b:md_link_heading, '\'), 'nW')
    if links_start == 0
        " Restore the cursor position before exiting if no signature is found
        call setpos('.', save_cursor)
        return
    endif

    let move_start = links_start
    let move_end = line('$')

    if hash_start < links_start
        keepjumps call append(line('$'), '')
        keepjumps execute links_start . ',' . line('$') . 'move ' . (hash_start - 1)
    endif
endfunction

if exists(':Alias') != 2 || exists('b:gitcommit_aliases')
    finish
endif
let b:gitcommit_aliases = 1

Alias -buffer -range lcr LinkConvertRange
Alias -buffer        lo  MdLinkOpen
Alias -buffer        lp  MdLinkPeek
Alias -buffer        lj  MdLinkJump
Alias -buffer        ldu MdLinkDeleteUnneededRefs
```
