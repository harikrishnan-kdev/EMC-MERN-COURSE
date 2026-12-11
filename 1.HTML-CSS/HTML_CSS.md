# HTML & CSS — Core Basics

This index links to the lessons in [`CoreBasics`](CoreBasics/). Topics are listed in lesson order. Click a lesson or an element name to open its file.

## CoreBasics lesson guide

| Lesson | Topics |
| --- | --- |
| [1-Elements.html](CoreBasics/1-Elements.html) | HTML document structure; headings and paragraphs; emphasis and importance; inline text semantics; ordered and unordered lists. This file is a growing lesson, while the reference below covers HTML elements generally. |
| [2-CSS-basics.html](CoreBasics/2-CSS-basics.html) | CSS fundamentals |
| [3-CSS-text-style.html](CoreBasics/3-CSS-text-style.html) | CSS text styling and typography |
| [4-CSS-layout.html](CoreBasics/4-CSS-layout.html) | CSS layout concepts |

## GitHub HTML preview URL tricks

### 1. HTML Preview

**URL format:**

```text
https://htmlpreview.github.io/?
```

- Copy the link above and paste it before your HTML file link.
- That's it.

**Example:**

```text
https://htmlpreview.github.io/?https://github.com/USERNAME/REPO/blob/main/CoreBasics/1-Elements.html
```

### 2. RawGitHack preview

**URL format:**

```text
https://raw.githack.com/
```

- Open the file on GitHub and click **Raw** to get its raw URL.
- Replace `raw.githubusercontent.com` in that URL with `raw.githack.com`.
- This method works for individual files like HTML, CSS, and JS.

**Example:**

```text
Raw URL:     https://raw.githubusercontent.com/USERNAME/REPO/main/CoreBasics/1-Elements.html
Preview URL: https://raw.githack.com/USERNAME/REPO/main/CoreBasics/1-Elements.html
```

### Quick notes

- No need to enable GitHub Pages.
- Repository should be public.
- Both methods allow HTML preview directly in a browser.

## HTML element reference

The table below is a broad reference to current HTML elements, not a list of only the elements used in the lesson file. Each element name links to [1-Elements.html](CoreBasics/1-Elements.html). Less widely supported elements are listed separately under [Experimental and evolving elements](#experimental-and-evolving-elements).

| Element | Category | Purpose |
| --- | --- | --- |
| [`<html>`](CoreBasics/1-Elements.html) | Document | Root of an HTML document |
| [`<head>`](CoreBasics/1-Elements.html) | Metadata | Holds document metadata and linked resources |
| [`<title>`](CoreBasics/1-Elements.html) | Metadata | Sets the document title |
| [`<base>`](CoreBasics/1-Elements.html) | Metadata | Sets the base URL for relative links |
| [`<link>`](CoreBasics/1-Elements.html) | Metadata | Links an external resource, commonly a stylesheet |
| [`<meta>`](CoreBasics/1-Elements.html) | Metadata; void | Provides metadata such as encoding and viewport settings |
| [`<style>`](CoreBasics/1-Elements.html) | Metadata | Embeds CSS rules |
| [`<body>`](CoreBasics/1-Elements.html) | Document | Holds the document's visible content |
| [`<address>`](CoreBasics/1-Elements.html) | Sectioning | Provides contact information for a person or organization |
| [`<article>`](CoreBasics/1-Elements.html) | Sectioning | Represents self-contained content |
| [`<aside>`](CoreBasics/1-Elements.html) | Sectioning | Represents content indirectly related to the main content |
| [`<footer>`](CoreBasics/1-Elements.html) | Sectioning | Represents footer content for a page or section |
| [`<header>`](CoreBasics/1-Elements.html) | Sectioning | Represents introductory or navigational content |
| [`<h1>`](CoreBasics/1-Elements.html) | Heading | Defines a level-one heading |
| [`<h2>`](CoreBasics/1-Elements.html) | Heading | Defines a level-two heading |
| [`<h3>`](CoreBasics/1-Elements.html) | Heading | Defines a level-three heading |
| [`<h4>`](CoreBasics/1-Elements.html) | Heading | Defines a level-four heading |
| [`<h5>`](CoreBasics/1-Elements.html) | Heading | Defines a level-five heading |
| [`<h6>`](CoreBasics/1-Elements.html) | Heading | Defines a level-six heading |
| [`<hgroup>`](CoreBasics/1-Elements.html) | Sectioning | Groups a heading with related subtitle content |
| [`<main>`](CoreBasics/1-Elements.html) | Sectioning | Holds the document's dominant content |
| [`<nav>`](CoreBasics/1-Elements.html) | Sectioning | Groups navigation links |
| [`<section>`](CoreBasics/1-Elements.html) | Sectioning | Represents a standalone thematic section |
| [`<search>`](CoreBasics/1-Elements.html) | Sectioning | Groups search or filtering controls |
| [`<blockquote>`](CoreBasics/1-Elements.html) | Text content | Represents an extended quotation |
| [`<dd>`](CoreBasics/1-Elements.html) | Description list | Provides a term's description or value |
| [`<div>`](CoreBasics/1-Elements.html) | Text content | Generic flow-content container |
| [`<dl>`](CoreBasics/1-Elements.html) | Description list | Groups terms and their descriptions |
| [`<dt>`](CoreBasics/1-Elements.html) | Description list | Provides a term in a description list |
| [`<figcaption>`](CoreBasics/1-Elements.html) | Figure | Captions a figure |
| [`<figure>`](CoreBasics/1-Elements.html) | Figure | Groups self-contained content, optionally with a caption |
| [`<hr>`](CoreBasics/1-Elements.html) | Text content; void | Marks a thematic break |
| [`<li>`](CoreBasics/1-Elements.html) | List | Represents a list item |
| [`<menu>`](CoreBasics/1-Elements.html) | List | Represents an unordered list of commands or items |
| [`<ol>`](CoreBasics/1-Elements.html) | List | Represents an ordered list |
| [`<p>`](CoreBasics/1-Elements.html) | Text content | Represents a paragraph |
| [`<pre>`](CoreBasics/1-Elements.html) | Text content | Preserves preformatted text and whitespace |
| [`<ul>`](CoreBasics/1-Elements.html) | List | Represents an unordered list |
| [`<a>`](CoreBasics/1-Elements.html) | Inline text | Creates a hyperlink when used with `href` |
| [`<abbr>`](CoreBasics/1-Elements.html) | Inline text | Marks an abbreviation or acronym |
| [`<b>`](CoreBasics/1-Elements.html) | Inline text | Draws attention to text without adding importance |
| [`<bdi>`](CoreBasics/1-Elements.html) | Inline text | Isolates text with bidirectional directionality |
| [`<bdo>`](CoreBasics/1-Elements.html) | Inline text | Overrides text direction |
| [`<br>`](CoreBasics/1-Elements.html) | Inline text; void | Inserts a line break |
| [`<cite>`](CoreBasics/1-Elements.html) | Inline text | Marks the title of a creative work |
| [`<code>`](CoreBasics/1-Elements.html) | Inline text | Marks a short code fragment |
| [`<data>`](CoreBasics/1-Elements.html) | Inline text | Associates content with a machine-readable value |
| [`<dfn>`](CoreBasics/1-Elements.html) | Inline text | Marks a term being defined |
| [`<em>`](CoreBasics/1-Elements.html) | Inline text | Marks stress emphasis |
| [`<i>`](CoreBasics/1-Elements.html) | Inline text | Marks text set apart from the surrounding prose |
| [`<kbd>`](CoreBasics/1-Elements.html) | Inline text | Marks user input |
| [`<mark>`](CoreBasics/1-Elements.html) | Inline text | Highlights text for reference |
| [`<q>`](CoreBasics/1-Elements.html) | Inline text | Represents a short inline quotation |
| [`<rp>`](CoreBasics/1-Elements.html) | Ruby annotation | Provides fallback punctuation for ruby annotations |
| [`<rt>`](CoreBasics/1-Elements.html) | Ruby annotation | Provides pronunciation or translation annotation text |
| [`<ruby>`](CoreBasics/1-Elements.html) | Ruby annotation | Groups ruby annotations with base text |
| [`<s>`](CoreBasics/1-Elements.html) | Inline text | Marks content that is no longer accurate or relevant |
| [`<samp>`](CoreBasics/1-Elements.html) | Inline text | Marks sample output from a computer program |
| [`<small>`](CoreBasics/1-Elements.html) | Inline text | Marks side comments or fine print |
| [`<span>`](CoreBasics/1-Elements.html) | Inline text | Generic phrasing-content container |
| [`<strong>`](CoreBasics/1-Elements.html) | Inline text | Marks content of strong importance |
| [`<sub>`](CoreBasics/1-Elements.html) | Inline text | Marks subscript text |
| [`<sup>`](CoreBasics/1-Elements.html) | Inline text | Marks superscript text |
| [`<time>`](CoreBasics/1-Elements.html) | Inline text | Represents a date, time, or duration |
| [`<u>`](CoreBasics/1-Elements.html) | Inline text | Marks text with a non-textual annotation |
| [`<var>`](CoreBasics/1-Elements.html) | Inline text | Marks a variable name |
| [`<wbr>`](CoreBasics/1-Elements.html) | Inline text; void | Marks an optional line-break opportunity |
| [`<area>`](CoreBasics/1-Elements.html) | Image; void | Defines a clickable region in an image map |
| [`<audio>`](CoreBasics/1-Elements.html) | Media | Embeds audio content |
| [`<img>`](CoreBasics/1-Elements.html) | Image; void | Embeds an image |
| [`<map>`](CoreBasics/1-Elements.html) | Image | Defines an image map for clickable image regions |
| [`<track>`](CoreBasics/1-Elements.html) | Media; void | Supplies timed text tracks for audio or video |
| [`<video>`](CoreBasics/1-Elements.html) | Media | Embeds video content |
| [`<embed>`](CoreBasics/1-Elements.html) | Embedded content; void | Embeds external content |
| [`<iframe>`](CoreBasics/1-Elements.html) | Embedded content | Embeds another HTML document |
| [`<object>`](CoreBasics/1-Elements.html) | Embedded content | Embeds an external resource |
| [`<picture>`](CoreBasics/1-Elements.html) | Image | Provides alternate image sources for different conditions |
| [`<source>`](CoreBasics/1-Elements.html) | Embedded content; void | Provides a media or image source |
| [`<canvas>`](CoreBasics/1-Elements.html) | Scripting | Provides a drawing area for scripts |
| [`<noscript>`](CoreBasics/1-Elements.html) | Scripting | Provides fallback content when scripting is unavailable |
| [`<script>`](CoreBasics/1-Elements.html) | Scripting | Embeds or links executable code or data |
| [`<del>`](CoreBasics/1-Elements.html) | Edits | Marks deleted content |
| [`<ins>`](CoreBasics/1-Elements.html) | Edits | Marks inserted content |
| [`<caption>`](CoreBasics/1-Elements.html) | Table | Provides a table caption |
| [`<col>`](CoreBasics/1-Elements.html) | Table; void | Represents one or more table columns |
| [`<colgroup>`](CoreBasics/1-Elements.html) | Table | Groups table columns |
| [`<table>`](CoreBasics/1-Elements.html) | Table | Represents tabular data |
| [`<tbody>`](CoreBasics/1-Elements.html) | Table | Groups the table's body rows |
| [`<td>`](CoreBasics/1-Elements.html) | Table | Represents a data cell |
| [`<tfoot>`](CoreBasics/1-Elements.html) | Table | Groups the table's footer rows |
| [`<th>`](CoreBasics/1-Elements.html) | Table | Represents a header cell |
| [`<thead>`](CoreBasics/1-Elements.html) | Table | Groups the table's header rows |
| [`<tr>`](CoreBasics/1-Elements.html) | Table | Represents a table row |
| [`<button>`](CoreBasics/1-Elements.html) | Form | Provides a clickable button |
| [`<datalist>`](CoreBasics/1-Elements.html) | Form | Provides suggested values for other controls |
| [`<fieldset>`](CoreBasics/1-Elements.html) | Form | Groups related form controls |
| [`<form>`](CoreBasics/1-Elements.html) | Form | Groups controls for submitting information |
| [`<input>`](CoreBasics/1-Elements.html) | Form; void | Provides an interactive data-entry control |
| [`<label>`](CoreBasics/1-Elements.html) | Form | Provides a caption for a form control |
| [`<legend>`](CoreBasics/1-Elements.html) | Form | Captions a fieldset |
| [`<meter>`](CoreBasics/1-Elements.html) | Form | Displays a scalar value within a known range |
| [`<optgroup>`](CoreBasics/1-Elements.html) | Form | Groups options in a select control |
| [`<option>`](CoreBasics/1-Elements.html) | Form | Represents a selectable option |
| [`<output>`](CoreBasics/1-Elements.html) | Form | Displays the result of a calculation or action |
| [`<progress>`](CoreBasics/1-Elements.html) | Form | Displays task completion progress |
| [`<select>`](CoreBasics/1-Elements.html) | Form | Provides a menu of options |
| [`<textarea>`](CoreBasics/1-Elements.html) | Form | Provides a multiline text-entry control |
| [`<details>`](CoreBasics/1-Elements.html) | Interactive | Creates a disclosure widget |
| [`<dialog>`](CoreBasics/1-Elements.html) | Interactive | Represents a dialog or other interactive component |
| [`<summary>`](CoreBasics/1-Elements.html) | Interactive | Labels a disclosure widget |
| [`<slot>`](CoreBasics/1-Elements.html) | Web Components | Defines a placeholder in a web component |
| [`<template>`](CoreBasics/1-Elements.html) | Web Components | Holds HTML that is not rendered immediately |

### Experimental and evolving elements

These elements are documented but have limited or evolving browser support.

| Element | Category | Purpose |
| --- | --- | --- |
| [`<geolocation>`](CoreBasics/1-Elements.html) | Experimental; interactive | Provides a control for requesting the user's location |
| [`<selectedcontent>`](CoreBasics/1-Elements.html) | Experimental; form | Displays the selected option's content in a customizable select |
| [`<fencedframe>`](CoreBasics/1-Elements.html) | Experimental; embedded content | Proposes a privacy-focused embedded browsing context |

## Void elements vs. self-closing syntax

| Comparison | Void elements in HTML | Self-closing syntax |
| --- | --- | --- |
| Meaning | A defined group of elements that cannot contain content and have no end tag | A trailing slash on a start tag; this is syntax, not a separate type of HTML element |
| HTML examples | [`<area>`](CoreBasics/1-Elements.html), [`<base>`](CoreBasics/1-Elements.html), [`<br>`](CoreBasics/1-Elements.html), [`<col>`](CoreBasics/1-Elements.html), [`<embed>`](CoreBasics/1-Elements.html), [`<hr>`](CoreBasics/1-Elements.html), [`<img>`](CoreBasics/1-Elements.html), [`<input>`](CoreBasics/1-Elements.html), [`<link>`](CoreBasics/1-Elements.html), [`<meta>`](CoreBasics/1-Elements.html), [`<source>`](CoreBasics/1-Elements.html), [`<track>`](CoreBasics/1-Elements.html), [`<wbr>`](CoreBasics/1-Elements.html) | Examples: [`<br />`](CoreBasics/1-Elements.html), [`<img />`](CoreBasics/1-Elements.html) |
| How HTML treats it | The element ends at its start tag. Do not write an end tag. | The slash is permitted but unnecessary on void elements. It does not close a non-void HTML element such as `<div />`. |

The list above contains all 13 void elements in HTML. SVG and MathML can also be embedded in HTML documents, but their elements belong to separate vocabularies and are not listed as HTML elements here.

## Obsolete and deprecated HTML elements

These historical elements are included for recognition, not as recommendations for new pages. Each name links to [1-Elements.html](CoreBasics/1-Elements.html).

| Element | Former purpose |
| --- | --- |
| [`<acronym>`](CoreBasics/1-Elements.html) | Marked acronyms; use `<abbr>` instead |
| [`<big>`](CoreBasics/1-Elements.html) | Enlarged text; use CSS instead |
| [`<center>`](CoreBasics/1-Elements.html) | Centered content; use CSS instead |
| [`<content>`](CoreBasics/1-Elements.html) | Former Web Components insertion point; use `<slot>` |
| [`<dir>`](CoreBasics/1-Elements.html) | Directory list; use `<ul>` |
| [`<font>`](CoreBasics/1-Elements.html) | Styled font size, color, and face; use CSS |
| [`<frame>`](CoreBasics/1-Elements.html) | Defined a frame in a frameset |
| [`<frameset>`](CoreBasics/1-Elements.html) | Contained frame elements |
| [`<image>`](CoreBasics/1-Elements.html) | Precursor to `<img>` |
| [`<marquee>`](CoreBasics/1-Elements.html) | Scrolling text |
| [`<menuitem>`](CoreBasics/1-Elements.html) | Defined a command in a popup menu |
| [`<nobr>`](CoreBasics/1-Elements.html) | Prevented text wrapping; use CSS instead |
| [`<noembed>`](CoreBasics/1-Elements.html) | Fallback content for unsupported embedded content |
| [`<noframes>`](CoreBasics/1-Elements.html) | Fallback content for browsers without frames |
| [`<param>`](CoreBasics/1-Elements.html) | Supplied parameters to an object; obsolete and formerly void |
| [`<plaintext>`](CoreBasics/1-Elements.html) | Treated following content as plain text |
| [`<rb>`](CoreBasics/1-Elements.html) | Marked ruby base text; no longer needed |
| [`<rtc>`](CoreBasics/1-Elements.html) | Grouped ruby semantic annotations |
| [`<shadow>`](CoreBasics/1-Elements.html) | Former Shadow DOM insertion point; use `<slot>` |
| [`<strike>`](CoreBasics/1-Elements.html) | Struck through text; use `<s>` or `<del>` as appropriate |
| [`<tt>`](CoreBasics/1-Elements.html) | Monospaced text; use CSS or a semantic element |
| [`<xmp>`](CoreBasics/1-Elements.html) | Displayed unparsed text; use `<pre>` and `<code>` |

For element definitions and support details, see the [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element).
