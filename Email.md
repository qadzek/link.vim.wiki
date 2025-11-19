To move all the URLs in the document body to the end of it, after a `Links:` header, add a file `~/.vim/ftplugin/mail.vim` with the following content:

```vim
let b:link_heading = 'Links:'
let b:link_heading_before = '^-- $'
let b:link_skip_line = '^>'
let s:body_range = '1/^\s*$/,/\%$\|'..b:link_heading_before..'\|\V\^'..escape(b:link_heading,'\')..'\$/-1'

autocmd BufWrite <buffer> silent! exe s:body_range..'LinkConvertRange'
```