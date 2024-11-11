# Concepts

Following concepts are used for development, but doesn't have to be used in final specification.

## Design Principles

Project is using bottom-up approach with layers building on top of each other adding gradually new functionality.

Some of the design principles:

* **Small steps** - Project should be build and evolve by adding small and independent functionality
* **Universality first** - Focus should be on support of wide range of use-cases and provide extensibility instead of fixed and compact structure
* **Abstraction** - Data should be defined using abstraction instead of vague description only

## Content

* [Development Steps](Concept-Development-Steps)
* [Numerical Encoding](Concept-Numerical-Encoding)
* [Data Structure](Concept-Data-Structure)
* [Type System](Concept-Type-System)
* [Parsing](Concept-Parsing)
* [Serialization](Concept-Serialization)
* [Central Catalog](Concept-Central-Catalog)
* [Transformations](Concept-Transformations)
* [Constraints](Concept-Constraints)
* [Data Meaning](Concept-Data-Meaning)
* [Progress](Concept-Progress)
  * [Order of Steps](Progress-Order-of-Steps) - Explanation of steps and order of their observance
  * [Numbers Encoding](Progress-Numbers-Encoding) - Used number&#039;s encoding types and their evolution
  * [Data Stream Structure](Progress-Data-Stream-Structure) - Data stream structure and as a sequence of blocks
  * [Introduction of the Types](Progress-Introduction-of-the-Types) - Declaration of block and attribute types and way how to use them
  * [Catalog of Specifications](Progress-Catalog-of-Specifications) - Catalog architecture and how to use it
  * [Block Transformation](Progress-Block-Transformation) - Techniques and specification for block transformation
  * [Object Abstraction](Progress-Object-Abstraction) - Using some parts of the object-programming paradigm
  * [Data Meaning](Progress-Data-Meaning) - The data meaning declarations represented by single block
* [Issues](Concept-Issues)
  * [Proposed Characteristics](Issue-Proposed-Characteristics)
  * [Protocol Levels](Issue-Protocol-Levels)
  * [Human Interfaces](Issue-Human-Interfaces)
  * [Relations Between the Blocks](Issue-Relations-Between-the-Blocks)
  * [Random Access Acceleration](Issue-Random-Access-Acceleration)
  * [Remote Procedures Calling](Issue-Remote-Procedures-Calling)
  * [Fragmentable Structure](Issue-Fragmentable-Structure)
  * [Programming Language Integration](Issue-Programming-Language-Integration)
  * [Stream Processing](Issue-Stream-Processing)
* [Formats](Concept-Formats)
  * [Format's Overview](Format-Overview)
  * [Constructions Metodology](Format-Constructions-Metodology)
  * [Visual Formats](Format-Visual-Formats)
  * [Audio Formats](Format-Audio-Formats)
  * [Meta Data Formats](Format-Meta-Data-Formats)
  * [Textual Formats](Format-Textual-Formats)
  * [Mathematical Data Formats](Format-Mathematical-Data-Formats)
  * [Programming Data Formats](Format-Programming-Data-Formats)
  * [Physical Data Formats](Format-Physical-Data-Formats)
  * [Social Data Formats](Format-Social-Data-Formats)
* [Protocol's Formalization](Concept-Formalization)
  * [Basic Thesis of the Project](Formalization-Thesis)
  * [Number's Encoding](Formalization-Encoding)
  * [Stream Processing](Formalization-Stream)
* [Subprojects](Concept-Subprojects)
  * [ProgJazy](Subproject-Progjazy) - Programming language with XBUP based AST source code representation
  * [XBUP-XML](Subproject-Xbup-Xml) - Experimental binary variant of XML based on XBUP
  * [XBUP-ASN.1](Subproject-Xbup-Asn1) - Experimental binary XBUP based variant of ASN.1 protocol
  * [UniCoIniSch](Subproject-Unicoinisch) - Abstract initialization communication sequence for contacting alien object without any prior knowledge
  * [ExDaBa](Subproject-Exdaba)
