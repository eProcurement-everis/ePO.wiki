## The Information Requirements Elicitation task

This version 2.0.0 of the ePO takes the following inputs for the elicitation of information requirements, axioms and business rules:

1. The _**Use Case 1 defined in version 1.00**_, [Data Journalism](https://github.com/eProcurement-everis/ePO/wiki/Use-case-1-Data-journalism); and
2. The _**Standards, business needs and Legislation**_ studied in the previous versions, plus the most recent developments;
3. The _**EU eProcurement Glossary**_, maintained by the ePO Working group; see [Glossary](https://github.com/eProcurement-everis/ePO/wiki/eProcurement-Glossary) and [Glossary Management](https://github.com/eProcurement-everis/ePO/wiki/Glossary-Management).

![Information Requirements and DED](https://github.com/eProcurement-everis/eProcurement-everis.github.io/blob/master/images/InformationRequirementsAndDED.png)

As explained in the [specification document](https://eprocurement-everis.github.io/#epo-v-20-0-objectives-and-scope), the developments in v2.0.0 focuses on two modules of the e-Tendering: e-Notification and e-Access.

The outcome of the task "Information Requirements Elicitation" are namely two artefacts:

1. The _**Information Requirements (IR v2.0.0)**_ already identified in [Information Requirements v1.00](https://github.com/eProcurement-everis/ePO/wiki/Information-Requirements-v1.00) and extended with new requirements: a natural-language (high-level) expression of information requirements identified namely throught the analysis of the Use Case 1; and

2. The _**Data Elements Dictionary (DED v2.0.0)**_: a [spread-sheet](https://github.com/eProcurement-everis/ePO/blob/master/02_IR_DED/eProcurement_DataEntryDictionary.xlsx) where the Use Case information requirements are broken down into more detailed information requirements, axyoms, business rules and annotations resulting from the analysis.

## The Data Elements Dictionary (DED v2.0.0)

Information Analysts need to, based on each information requirement, make decisions like determining whether an element is an entity representing a "_**class**_" of objects or a basic "_**attribute**_" of the class, and per each attribute identify the type value that should be expected for that attribute (e.g. a code, an identifier, a date, a time, a text, etc.).

Classes in turn are linked amongst themselves and those links are to be represented with "_**properties**_" that need to be identified with a name (a term), and defined properly based on constraints (e.g. "_**cardinality**_"), "_**axioms*_ (e.g. "class A is equivalent to class B"), or "_**business rules**_ (e.g. "If the Procurement Procedure is divided into Lots then this element is mandatory)".

One way of listing this information is using a table (in a spread-sheet, for example) with the following columns and rows:

![ePO DED](https://github.com/eProcurement-everis/eProcurement-everis.github.io/blob/master/images/ePO_DED.png)

**Columns**:

* **A - "IR#ID"**: Reserved to link each entry of the Dictionary (each element) with the general or concrete information requirement that generated the class, attribute or property;

* **B - "ePO Business Term"**: Contains a label in English ("the term") assigned by the analysts to each class or property of the Dictionary. Beware that: (i) _**A term is a set of one or more words that represent a concept**_; (ii) all the concepts of the ePO Ontology are defined in the [ePO Glossary](https://github.com/eProcurement-everis/ePO/wiki/eProcurement-Glossary); and (iii) the analysts sometimes decide to shorten the text (the label) of the term by combining differently the words of the term or by eliminating some words (e.g. "Access Tool URI" instead of "URI of the Access Tool"). The reason for this is that at desing and implementation time the name of the classes and properties need to be simple and yet self-explanatory. When this happens, the rewording MUST be agreed with the Working Group.

* **C - "Concept Definition"**: The definition of each concept as it appears in the ePO Glossary.

* **D - "Examples**": When considered useful to better illustrate the concept, this column contains examples. Concept definitions SHOULD not contain examples (hence the [ISO 11179-3:2015](https://infostore.saiglobal.com/Store/Details.aspx?ProductID=1777745) defines a special field for documenting the examples for data elements that may be registered for automatic discovery and reuse). 

* **E - "Comments**: notes and observations by the analysts that may be relevant at design time; e.g. "Buyer Category - This make sense especially, but perhaps not uniquelly, in the case of Framework Agreements where the Buyer can have an "Added Category"; or "Buyer Role - Two roles identified so far: "Central Purchasing Body" and "Buyer On Behalf Of Other Procuring Entities", etc.)


