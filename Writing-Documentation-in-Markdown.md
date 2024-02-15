This is a basic guide on using Markdown, which we will be using in our technical documentation.
Markdown is a basic formatting syntax that allows plain text documents to be rendered in a more readable way.
You can read a more detailed markdown guide [here](https://www.markdownguide.org/basic-syntax/)

## Headings
Headings are made using `#` characters at the beginning of the line. <br>
The more `#` symbols there are the smaller the heading will be. <br>
There are a total of 6 heading levels, using 1 - 6 `#` symbols each. <br>
```
# Heading 1 (Titles)
## Heading 2 (Heading)
### Heading 3 (Subheading)
#### Heading 4
##### Heading 5
###### Heading 6
```

## Whitespace
Extra whitespace in the Markdown generally does not get rendered out when displayed. <br>
    Extra space at the start of the line usually does not get rendered. <br>
The only place where whitespace has  an effect is in blank lines between paragraphs. For example:
```
paragraph

paragraph
```
will cause the two paragraphs to have a large amount of space separating them, treating them as separate paragraphs.

Lines of text that do not have an extra blank line between them will be treated as if they are in the same paragraph.
If you want to limit the line width within a paragraph, you can use `<br>` to create a soft line-break.
The next line will still be part of the same paragraph, but will be on the next line.
Use this to make the text more readable and prevent large ungainly blocks of text.

## Emphasis
**Bold** text can be marked with `**` being placed on ***both*** sides of the bolded text.

*Italic* text can be marked with `*` being placed on ***both*** sides of the italicized text.

Using both requires combining both by placing `***` on ***both*** sides of the text.

## Lists
Lists come in 2 flavors, ordered lists and unordered lists.

Ordered lists use the format `#. text`. Technically speaking, the numbers don't need to be in numerical order, but they should start with 1. <br>
You can make sublists by indenting an item with a tab or 4 spaces.

Unordered lists use the format `- text`. You can also make sublists by indenting the next element. <br>
You can augment unordered lists to turn them into checkboxes: `- [ ]` for unchecked and `- [x]` for checked.

## Code
Code is added by surrounding text with backticks <code>`</code>. <br>
Wrap text with singular backticks to keep the code block in line with the rest of the text.
Wrap large blocks of code with 3 backticks on both ends to put it in a large code block.

## Links
Links are created in the format `[text](url)`. <br>
Links can refer to local files in the repository, on your computer, or on the web. Obviously the URL will only work if the resource is actually available.

## Images
Images are created in the format `![alt text](url)`. <br>
Images work almost exactly like links, but tell the Markdown renderer to render the content at the URLs location instead of just linking to it.

## Blockquotes
Blockquotes are denoted with a `>` symbol at the start of the line. <br>
Blockquotes can contain other markdown formats like lists, headings, and emphasis. <br>
Blockquotes can contain other blockquotes. <br>
Blockquotes end when the paragraph ends, you can make a multi-paragraph blockquote by using the `>` on each new line (including the blank one) in the quoted text.
