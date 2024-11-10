# Project: XBUP-XML

This document is part of the eXtensible Binary Universal Protocol project documentation. Provides description of the project for the creation of a prescription to save the XML document in XBUP format.

## Introduction
The aim of XBUP-XML is to create a set of standard rules for the transfer of XML documents into the form of binary XBUP protocol and matching any semantic meaning the document.

## Motivation

XML is a general text format for the representation of any data with description of the data blocks using words or abbreviations in selected language. The text representation of the markup symbols, however, has some drawbacks, especially in terms of performance and size. Therefore, there were attempts to create a <a href="http://www.w3.org/XML/Binary/" class="urlextern" title="http://www.w3.org/XML/Binary/"  rel="nofollow">binary XML</a> variants that would introduce some positive aspects of the binary form, while resolving the negative. Although the objectives of the Protocol XBUP are somewhat different, it should be possible to use it appropriately and to represent the XML document in some useful binary form.

### Principles

Proposal describe way how to represent various text XML items while maintaining the necessary information:

* Tree structure of tags
* Attribute sequence tags
* The names of tags, attributes
* Attribute values and text nodes
* Comments, instructions for processing and other ancillary items
* Namespaces, DOCTYPE, XMLSchema, RelaxNG, Schematron etc…

## XML Data Encoding

The following variant is only an indicative idea of the possible solutions. There is white characters other than the elements which are not processed.

XML has the following types of items:

* Document – Element (maximum of one), ProcessingInstruction, Comment, DocumentType (maximum of one)
* DocumentFragment – Element, ProcessingInstruction, Comment, Text, CDATASection, EntityReference
* DocumentType – no children
* EntityReference – Element, ProcessingInstruction, Comment, Text, CDATASection, EntityReference
* Element – Element, Text, Comment, ProcessingInstruction, CDATASection, EntityReference
* Attr – Text, EntityReference
* ProcessingInstruction – no children
* Comment – no children
* Text – no children
* CDATASection – no children
* Entity – Element, ProcessingInstruction, Comment, Text, CDATASection, EntityReference
* Notation – no children

### Document Header

Document starts with the specification block followed by XML document node. It has the following items:

*XML/Document (0):*

UBPointer PrologPointer  
UBPointer ElementPointer  
UBPointer MiscPointer  

The first shows the links to XML Prolog with the following attributes:

*XML/Prolog (1):*

UBPointer DeclarationPointer  
UBPointer DocTypePointer  
UBPointer MiscPointer  
UBPointer MiscAfterDTPointer  

All items are optional. MiscAfterDTPointer line should be present only if the DocTypePointer is empty. DocTypePointer refers to the type of ML/Doctype. DeclarationPointer refers to the block type:

*XML/Declaration (2):*

XBVersion XMLVersion  
UBPointer EncodingPointer  
UBPointer StandalonePointer  

EncodingPointer which refers to the type of “text/Encoding Type” and StandalonePointer to Boolean type.

*Example: &lt;?xml version=“A.B” encoding=“UTF-8”?&gt;*

Here is a description of the XML/Misc (3) structure, which is the List type. It may include items of the XML/Comment (4) type, or XML/Processing Instruction (5).

Item type XML/Comment is a text string, which may not include two characters ”–” in a row. Processing instruction includes another attribute

*XML/Processing Instruction (5)*

UBPointer PITargetPointer  
UBPointer PIStringPointer  

PITargetPointer refers to a string of XML/PITarget (6), which may not be equal to “XML”, regardless of the size of characters. PIStringPointer refers to a string XML/PIString (7), which may not contain characters in a row ”?&gt;”.

### Document Tag

There are two basic document elements. XML/Element is an extension of List type, with following values:

*XML/Tag (8)*

UBPointer TagName  
UBPointer AttributeListPointer  
UBList Content  

Items of the content list may be one of the following types:
* Text/StringList
* XML/Processing Instruction (5)
* XML/Comment (4)
* XML/CData (10)

XML/CData is a text string, which may not include a sequence of characters ”]]&gt;”. Text data are converted in the translation using XML references.

If there is a need for some reason to distinguish an empty element and a non-empty element without content, it is possible to use following block.

*XML/EmptyTag (9)*

UBPointer AttributeName  
UBPointer AttributesPointer  

### Tag&#039;s Attributes

Tag attributes can be expressed as a list of XML attributes / Attribute List (11) containing the specific XML attributes / Attribute (12) with the following values:

UBPointer AttributeName  
UBPointer AttributeValue  

## Related Formats

*ML/DocType (1):*

UBPointer NamePointer  
UBPointer ExternalIDPointer  
UBPointer InternalPointer  

## The Resulting Specification Format

Combining placed groups and blocks is a test specification for the format.

* 1: XML Document Group
  * 0: XML/Document
  * 1: XML/Prolog
  * 2: XML/Declaration
  * 3: XML/Misc
  * 4: XML/Comment
  * 5: XML/Processing Instruction
  * 6: XML/PITarget
  * 7: XML/PIString
  * 8: XML/Tag
  * 9: XML/EmptyTag
  * 10: XML/CData
  * 11: XML/Attribute List
  * 12: XML/Attribute
* 2: Text Blocks Group
* 3: SGML Group

### An Example Document

Here is an example of simple document conversion into a binary form.

Source XHTML document:

```
&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot;?&gt;
&lt;!DOCTYPE html PUBLIC &quot;-//W3C//DTD XHTML 1.0 Transitional//EN&quot; &quot;http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd&quot;&gt;
&lt;html xmlns=&quot;http://www.w3.org/1999/xhtml&quot; xml:lang=&quot;en&quot; lang=&quot;en&quot;&gt;
&lt;head&gt;
&lt;title&gt;Web Page&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;h1&gt;Welcome!&lt;/h1&gt;
&lt;/body&gt;&lt;/html&gt;
```

The total size: 317 bytes

<table border="1"><tr><th>Code</th><th>Description</th></tr>
<tr><td>FE 00 58 42 00 01</td><td>File Header</td></tr>
<tr><td>07 80 C2 00 00 03 01 02</td><td>Specification Tag</td></tr>
<tr><td>0A 00 00 08 05 63 00 00 00 00 01</td><td>Link to format specification in catalog (example)</td></tr>
<tr><td>06 80 B0 01 00 01 02</td><td>XML/Document: Root tag of the XML document</td></tr>
<tr><td>05 7A 01 01 01 02</td><td>XML/Prolog</td></tr>
<tr><td>06 05 01 02 01 00 01</td><td>XML/Declaration</td></tr>
<tr><td>04 00 02 01 00</td><td>Text/Encoding: encoding value</td></tr>
<tr><td>06 67 03 01 01 02 03</td><td>SGML/DocType</td></tr>
<tr><td>01 04[68 74 6D 6C]</td><td>Data: html</td></tr>
<tr><td>01 26[2D 2F 2F 57 33 43 2F 2F 44 54 44 20 58 48 54 4D 4C 20 31 2E 30 20 54 72 61 6E 73 69 74 69 6F 6E 61 6C 2F 2F 45 4E]</td><td>Data: "-//W3C//DTD XHTML 1.0 Transitional//EN"</td></tr>
<tr><td>01 37[68 74 74 70 3A 2F 2F 77 77 77 2E 77 33 2E 6F 72 67 2F 54 52 2F 78 68 74 6D 6C 31 2F 44 54 44 2F 78 68 74 6D 6C 31 2D 74 72 61 6E 73 69 74 69 6F 6E 61 6C 2E 64 74 64]</td><td>Data: "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"</td></tr>
<tr><td>08 80 27 01 08 01 02 02 03</td><td>XML/Tag: Root tag</td></tr>
<tr><td>01 04[68 74 6D 6C]</td><td>Data: "html"</td></tr>
<tr><td>05 4F 01 0B 03 01</td><td>XML/Attribute List</td></tr>
<tr><td>05 25 01 0C 01 02</td><td>XML/Attribute</td></tr>
<tr><td>01 05[78 6D 6C 6E 73]</td><td>Data: "xmlns"</td></tr>
<tr><td>01 1C[68 74 74 70 3A 2F 2F 77 77 77 2E 77 33 2E 6F 72 67 2F 31 39 39 39 2F 78 68 74 6D 6C]</td><td>Data: "http://www.w3.org/1999/xhtml"</td></tr>
<tr><td>05 0E 01 0C 01 02</td><td>XML/Attribute</td></tr>
<tr><td>01 08[78 6D 6C 3A 6C 61 6E 67]</td><td>Data: "xml:lang"</td></tr>
<tr><td>01 02[65 6E]</td><td>Data: "en"</td></tr>
<tr><td>05 0A 01 0C 01 02</td><td>XML/Attribute</td></tr>
<tr><td>01 04[6C 61 6E 67]</td><td>Data: "lang"</td></tr>
<tr><td>01 02[65 6E]</td><td>Data: "en"</td></tr>
<tr><td>07 17 01 08 01 00 01 02</td><td>XML/Tag</td></tr>
<tr><td>01 04[68 65 61 64]</td><td>Data: "head"</td></tr>
<tr><td>07 09 01 08 01 00 01 02</td><td>XML/Tag</td></tr>
<tr><td>01 05[74 69 74 6C 65]</td><td>Data: "title"</td></tr>
<tr><td>01 08[57 65 62 20 50 61 67 65]</td><td>Data: "Web Page"</td></tr>
<tr><td>07 1C 01 08 01 00 01 02</td><td>XML/Tag</td></tr>
<tr><td>01 04[62 6F 64 79]</td><td>Data: "body"</td></tr>
<tr><td>07 0E 01 08 01 00 01 02</td><td>XML/Tag</td></tr>
<tr><td>01 02[68 31]</td><td>Data: "h1"</td></tr>
<tr><td>01 08[57 65 6C 63 6F 6D 65 21]</td><td>Data: "Welcome!"</td></tr>
</table>

The total size: 335 bytes

### Elements with Indexed Name

One possible optimization is the identification of elements by using the identification numbers instead of text items.
