# alert, emerg.

#

LogLevel warn

The possible values here are debug, info, notice, warn, error, crit, alert, and emerg in order from lowest to highest. Only the level you specify plus higher levels will be logged; all lower levels will be ignored.

The next section contains several directives specifying the format that log messages will appear in:

<IfModule log_config_module>

Chapter 1 Introduction to Web Servers

The formats are specified in C’s sprintf format. These formats are relatively straightforward and easily understood. Also specified in this section are the name and location of the access log. The directives in this section are executed only if the corresponding module is loaded previously.

The next section uses the Alias module to further alias other subdirectories.

<IfModule alias_module>

This module created fake entries in the Apache document directory tree, which can be referred to by the user. An example of this is the /cgi-bin subdirectory, which can hold programs to be executed by the user’s browser to produce a dynamic HTML page. The directives in this section are executed only if the corresponding module is loaded previously.

The following section sets the characteristics for the /cgi-bin subdirectory:

<Directory "/var/www/cgi-bin">

The directives in this section make whatever programs are within the /cgi-bin subdirectory executable and readable for the user browser.

The next section adds default actions for certain file types that can be executed by the browser if it is supported by the browser.

<IfModule mime_module>

There are a number of actions based on file type(s) specified here. The directives in this section are executed only if the corresponding module is loaded previously.

When the server provides output to the browser, we need a default character set to use in case the HTML page does not specify one.

AddDefaultCharset UTF-8

Chapter 1 Introduction to Web Servers

The previous directive sets the UTF-8 character set as the default character set to be used by all web pages when no character set is explicitly set within the web page.

The next section gives hints to the server about various file types:

<IfModule mime_magic_module>

The mod_mime_magic module allows the server to use various hints from the contents of the file itself to determine its type. The directives in this section are executed only if the corresponding module is loaded previously.

The next section enables the operating system to return a file to the client:

#EnableMMAP off

EnableSendfile on

On systems that support it, memory-mapping or the sendfile syscall may be used to return files to the browser. This usually improves server performance but must be turned off when serving from a networked-mounted file system or if support for these functions is otherwise broken on your system.

Lastly, additional configuration files may be included.

IncludeOptional conf.d/*.conf

If the Apache server is supporting one or more virtual machines, then this location will usually contain a file for the configuration of each virtual machine. All the directives usually contained in one of these files have been shown previously, although you may find they contain additional directives to support functions needed by one or more virtual machines.

As you can see, Apache supports many directives to configure the server, many of which have not been discussed in this chapter. A really good Apache reference manual is required to make full use of the power of the server. Later in this book we look at some additional directives for use in our discussion of dynamic web pages.

Chapter 1 Introduction to Web Servers

**Organizing Your Web Server**

This topic, while at first glance appears to be simple, is actually fraught with potential problems of your own making. It is so easy to fall into traps when organizing a website that this topic deserves special treatment.

The problems that you can create for yourself all revolve around security. In the previous section, the default configuration points the DocumentRoot to a location that in the beginning looks pretty safe because it is mostly empty. The problem comes when you point the DocumentRoot to some other spot on your file system. Apache has no idea if you have just created a problem for yourself.

We need to examine the potential problems that you can make for yourself both now and in the future.

**Operating System Links**

Operating system links (created with the ln command) create a shortcut to another part of the file system. While this may seem like a nice way to build certain parts of your file system for use by Apache, you should be extremely careful when doing so. Not only can links bring in some features you would otherwise have to duplicate, but they can also bring in unintended files that either might be sensitive from a security point of view or not readable by the Apache user (that can be good or bad depending on the circumstances).

Remember also that when you bring other parts of the file system into Apache’s root, you may or may not have administrative privileges on that part of the file system. This means others can make changes to the file system that might have an adverse impact on your expectations.

Ownership of files being brought into Apache’s purview can also be a problem. Apache may not be able to read these files, so that needs to be evaluated for your circumstances. Also, ownership of these files can change at any time, and that may have a negative impact on the usability of your site.

Lastly, new files may be added at any time, and older files may be deleted at any time. You may or may not get notifications about these additions/deletions, but they could have impacts on your website and need to be evaluated *before* they occur, not after.

**Apache Directives**

The Apache directives Alias and ScriptAlias are similar to the operating system ln command in that they bring in other parts of the local file system to the file system created by Apache. The only real difference is that the Alias and ScriptAlias directives are logical and not physical; i.e., only Apache can see them, and they do not really exist in the file system.

But from the perspective of the web administrator, they have the same potential problems as real links. All the problems listed in the previous section also apply to these directives.

**Summary**

This chapter introduced you to web servers in general with specific focus on the Apache web server. I also introduced you to some web server concepts as well as some topics specific to Apache.

I introduced you to Apache’s configuration file and described the required and optional features available to the administrator when configuring Apache.

Lastly, I introduced you to some potential problems you may run into when organizing your website’s file system.

**CHAPTER 2**

**HTML Pages and CSS**

This chapter is all about Hypertext Markup Language (HTML) and the corresponding Cascading Style Sheets (CSS) language. This is just an introduction, and it is highly recommended that you obtain specialized references on both of these topics to gain a complete understanding of how these languages work together to present information to the user.

The HTML language has a long history going back to the 1970s. It is what is known as a *tag language*. It uses special tags within the text within your HTML page to identify different kinds of text. There are tags to identify paragraphs, numbered lists, definition lists, headings, tables, forms, images, and many other parts.

The CSS language actually comes in two forms. The first form of the language is attached to HTML tags as attributes. The second form of the language is as a stand-alone document that completely describes how the document is to be formatted. We will describe this in more detail later in this chapter.

**HTML Tags**

HTML tags have a long history going back to the Generalized Markup Language (GML) tag system invented by IBM. GML was the result of modernizing an earlier language that described both the formatting of a document and the style of the document. In the early days of printing hardware, there was not much differentiation between the printer and the

© David Ashley 2020

D. Ashley, *Foundation Dynamic Web Pages with Python*,

[`doi.org/10.1007/978-1-4842-6339-6_2`](https://doi.org/10.1007/978-1-4842-6339-6_2#DOI)

Chapter 2 HTML Pages and CSS

formatting of a document. But as the number and variations of printers increased, the need to separate the style of the document from identifying the elements of a document increased dramatically. By the beginning of the 1980s, there were hundreds of different kinds of printers including character-, line-, and laser-based. This increase really exploded during the 1980s.

This explosion of printing hardware required a rethinking of content versus style. In this way, a style can be tuned to an output device while the content remains unchanged. The IBM GML language evolved during the 1980s into the Standardized General Markup Language (SGML) tag language. This was a relatively short-lived standard as it was hard to learn, extensive, and practically unusable to write documents of any kind. But it did become the basis for two child languages: HTML and XML. These two languages used many of the concepts pioneered in SGML and left out anything not really needed for their purpose.

HTML has gone through several revisions since its first release in the early 1990s. Currently, we are at version 5.0 of HTML. This version has taken on a few characteristics of the XML language and added comprehensive use of CSS to form a language that is easy to use and code for even neophytes. The number of tags has been kept to a minimum, and they are easy to remember. There are any number of reference books to help you learn to code your documents with HTML and CSS, but they have a limitation in that they usually show you how to write relatively simple HTML pages. What they do not concentrate on is how to write dynamic web pages, i.e., pages that can change based on input from the user or the data itself.

Although CSS is undeniably integral to HTML, this book will only cover the basics of that integration. Any CSS reference will cover thesame material in more detail, and I will leave that to you to learn.

Chapter 2 HTML Pages and CSS

**Document and Metadata Tags**

Table 2-1 summarizes the document and metadata tags. These tags are used to describe the superstructure of your document’s HTML page. These tags provide information to the browser concerning the document, define the styles, and specify any scripts used by the document.

Many of the descriptions were taken from other sources on the Web and elsewhere. Any mistakes in the text are mine alone.

***Table 2-1.** The Document/Metadata Tags*

**Tag**

**Description**

**Type**

<base>

sets the base for all relative URLs.

Metadata

<body>

denotes the contents of the document.

n/a

<DOCTYPE> the first tag that should appear in your document. It denotes the document type to identify it to the browser. this not a real HTML tag, just an identifier.

<head>

Contains the document metadata.

n/a

<html>

Indicates the start of HTML in a document.

n/a

<link>

defines a relationship with an external resource. Metadata

<meta>

provides information about the document.

Metadata

<noscript> Contains content that will be displayed when scripting is disabled or unavailable in the browser.

Metadata/phrasing

<script>

defines a script block, either inline or in an external file.

Metadata/phrasing

<style>

defines a CSS style.

Metadata

<title>

sets the title for the document.

Metadata

Chapter 2 HTML Pages and CSS

**The Text Tags**

The text tags are applied to content to give basic structure and meaning.

Table 2-2 summarizes these tags.

***Table 2-2.** The Text Tags*

**Tag**

**Description**

**Type**

<a>

Creates a hyperlink.

phrasing/flow

<abbr>

denotes an abbreviation.

phrasing

<b>

Offsets a span of text without additional emphasis or phrasing importance.

phrasing

<br>

denotes a line break.

phrasing

<cite>

denotes the title of another work.

phrasing

<code>

denotes a fragment of computer code.

phrasing

<del>

denotes text that has been removed from the document. phrasing/flow

<dfn>

denotes the definition of a term.

phrasing

<em>

denotes a span of text with emphasis.

phrasing

<i>

denotes a span of text that is of a different nature than the surrounding content, such as a word from another language.

phrasing

<ins>

denotes text that has been inserted into the document.

phrasing/flow

<kbd>

denotes user input.

phrasing

<mark>

denotes content that is highlighted because of its relevance in another context.

phrasing

<q>

denotes content quoted from another source.

phrasing

<rp>

denotes parameters for use with the <ruby> tag.

phrasing

<rt>

denotes a notation for use with the <ruby> tag.

phrasing

<ruby>

denotes notation to be placed above or to the right of characters in a logographic language.

phrasing

<s>

denotes text that is no longer accurate.

phrasing

<samp>

denotes output from a computer program.

phrasing

<small>

denotes fine print.

phrasing

<span>

a generic tag that does not have any semantic meaning of its own. Use this tag to apply global attributes without imparting additional semantic significance.

phrasing

<strong> denotes text that is important.

phrasing

<sub>

denotes subscript text.

phrasing

<sup>

denotes superscript text.

phrasing

<time>

denotes a time and/or date.

phrasing

<u>

Offsets a span of text without additional emphasis or phrasing importance.

phrasing

<var>

denotes a variable from a program or computer system. phrasing

<wbr>

denotes a place where a line break can be safely placed. phrasing **Grouping Content Tags**

The tags in Table 2-3 are used to associate related content into groups.

Chapter 2 HTML Pages and CSS

***Table 2-3.** The Grouping Tags*

**Tag**

**Description**

**Type**

<blockquote> denotes a block of content quoted from another source.

Flow

<dd>

denotes a definition with a <dl> tag.

n/a

<div>

a generic element that does not have any predefined semantic significance. This is the flow equivalent of the <span> tag.

Flow

<dl>

denotes a description list that contains a series of terms and definitions.

Flow

<dt>

denotes a term within the <dl> tag.

n/a

<figcaption> denotes a caption for a <figure> tag.

n/a

<figure>

denotes a figure.

Flow

<hr>

denotes a paragraph-level thematic break.

Flow

<li>

denotes an item in a <ul>, <ol>, or <menu> tag.

n/a

<ol>

denotes an ordered list of items.

Flow

<p>

denotes a paragraph.

Flow

<pre>

denotes content whose formatting should be preserved.

Flow

<ul>

denotes an unordered list of items.

Flow

**Sectioning Tags**

The tags in Table 2-4 are used to break down the content so that each concept, idea, or topic is isolated.

Chapter 2 HTML Pages and CSS

***Table 2-4.** The Section Tags*

**Tag**

**Description**

**Type**

<address> denotes contact information for a document or article Flow

<article> denotes an independent block of content Flow

<aside>

denotes content that is tangentially related to the surrounding content

Flow

<details> Creates a section the user can expand to get additional details Flow

<footer>

denotes a footer region

Flow

<h1-h6> denotes a heading level

Flow

<header>

denotes a heading region

Flow

<hgroup>

hides all but the first of a set of headings from the document Flow

outline

<nav>

denotes a significant concentration of navigation elements Flow

<section> denotes a significant concept or topic Flow

<summary> denotes a title or description for the content in an enclosing <details> tag

n/a

**Creating Tables**

The tags in Table 2-5 are used to create tables or show data in a grid.

Chapter 2 HTML Pages and CSS

***Table 2-5.** The Table Tags*

**Tag**

**Description**

**Type**

<caption>

adds a caption to a table

n/a

<col>

denotes a single column

n/a

<colgroup>

denotes a group of columns

n/a

<table>

denotes a table

Flow

<tbody>

denotes the body of the table

n/a

<td>

denotes a single table cell

n/a

<tfoot>

denotes a footer for a table

n/a

<th>

denotes a single header cell

n/a

<thead>

denotes a header for the table

n/a

<tr>

denotes a row of table cells

n/a

**Creating Forms**

The tags in Table 2-6 are used for creating HTML forms you can use to obtain input from the user.

***Table 2-6.** The Form Tags*

**Tag**

**Description**

**Type**

<button>

denotes a button that will submit or reset the form.

phrasing

this can also be used as a generic button.

<datalist>

defines a set of suggested values for the user.

Flow

<fieldset>

denotes a group of forms tags.

Flow

<form>

denotes an HTML form.

Flow

<label>

denotes a label for a form element.

phrasing

<legend>

denotes a descriptive label for a <fieldset> tag.

n/a

<optgroup>

denotes a group of related <option> tags.

n/a

<option>

denotes an option to be presented to the user.

phrasing

<output>

denotes a result of a calculation.

phrasing

<select>

presents the user with a fixed set of options.

phrasing

<textarea>

allows the user to enter multiple lines of text.

phrasing

**Embedding Content Tags**

The tags presented in Table 2-7 are used to embed content into an HTML document.

***Table 2-7.** The Embedding Content Tags*

**Tag**

**Description**

**Type**

<area>

denotes an area for a client-side image

phrasing

<audio>

defines an audio resource

n/a

<canvas>

provides a dynamic graphics canvas

phrasing/flow

<embed>

embeds content in an HTML document using a plugin phrasing

<iframe>

embeds one document in another by creating a browsing context

phrasing

<img>

embeds an image

phrasing

<map>

denotes the definition of a client-side image map

phrasing/flow

<meter>

embeds a representation of a numeric value displayed within the range of possible values

phrasing

<object>

embeds content in an HTML document and can also be used to create browsing contexts and to create client-side image maps

phrasing

<param>

denotes an option to be presented to the user

phrasing

<progress> embeds a representation of progress toward a goal or completion of a task

phrasing

<source>

denotes a media resource

n/a

<svg>

denotes structured vector content

n/a

<track


