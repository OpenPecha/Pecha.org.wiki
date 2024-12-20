## Description of sefaria's string grouping

### Where did string grouping is applied on ?
- String grouping is mainly applied on webfont.

### Why not on string size and other attributes like color ?
- For string size and colors there is no need to apply grouping as these css can be directly applied on the string classname.

### Webfont string grouping logic that sefaria applied in css: 

***

- In css, it checks whether the language is Tibetan or English as can be seen below\
`* {`\
    `--tibetan-font-conditional: var(--is-tibetan) var(--tibetan-font);`\
    `font-family: var(--tibetan-font-conditional), var(--english-font);`\
`}`
- For Website language in Tibetan `--tibetan-font-conditional` variable is applied , and for website language in English, `--english-font` variable will be applied.
- `--tibetan-font-conditional` has two conditions, they are `var(--is-tibetan)` and `var(--tibetan-font)`
- In `var(--is-tibetan)` variable, there are all the list of classname that should be applied for tibetan strings
- In `var(--tibetan-font)` variable, there are either `var(--tibetan-serif-font-family)` or `var(--tibetan-sans-serif-font-family)`
- In `var(--tibetan-serif-font-family)` variable, right now we have pass "Monlam Uni OuChan2" webfont.
- In `var(--tibetan-sans-serif-font-family)` variable, right now we have pass "Monlam-bodyig Regular" webfont.

- For the website language in english, `var(--english-font)` is applied.
- In `var(--english-font)` there are either `--english-sans-serif-font-family: "Roboto";` or `--english-serif-font-family: "IndUni-P-Regular";`

## List of changes need to be applied based on pecha.org's need are here [card](https://github.com/orgs/OpenPecha/projects/87/views/1?filterQuery=iteration%3A&pane=issue&itemId=74606184&issue=OpenPecha%7Cpecha.org-roadmap%7C72)
