To move all the URLs in the body text to the end of it, after a 'Links:' header, 
add a file `.vim/ftplugin/gitcommit.vim` reading

```vim
if !empty(findfile('ftplugin/markdown/vim-md-link.vim', &rtp))
    runtime ftplugin/markdown/vim-md-link.vim
endif

if exists(':MdLinkProcessConvert') != 2 | finish | endif

let b:md_link_heading = 'Links:'
let b:md_link_heading_before = '^# ------------------------ >8 ------------------------$'
let b:md_link_skip_line = '^#'
let s:body_range = '1,/' . b:md_link_heading_before.'\|\V\^'.escape(b:md_link_heading,'\') . '\$/-1'

autocmd BufWrite <buffer> silent! exe s:body_range..'MdLinkProcessConvert'

if exists(':Alias') != 2 || exists('b:gitcommit_aliases')
    finish
endif
let b:gitcommit_aliases = 1

Alias -buffer -range lpc LinkProcessConvert
Alias -buffer        lo  MdLinkOpen
Alias -buffer        lp  MdLinkPeek
Alias -buffer        lj  MdLinkJump
Alias -buffer        ldu MdLinkDeleteUnneededRefs
```
