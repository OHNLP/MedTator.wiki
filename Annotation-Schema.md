MedTator supports customized annotation schema for different tasks. Users could define an annotation schema by creating a text file. We adopt the same DTD (Document Type Definitions) file format used by [MAE](https://github.com/keighrim/mae-annotation/wiki/defining-dtd) (Stubbs, 2011; Rim, Kyeongmin, 2016) as our schema file definition, which includes the following three parts:

* Task name: the name of this schema, which is used as the task identification
* Concept name: the concept to be tagged in this task
* Concept attribute: the attribute of the concept that describes certain aspects

The schema file is a plain text file with a `.dtd` extension, and it follows the basic specification for DTD declaration. We only implemented the necessary specifications required by defining our annotation task, so it doesn’t support full functionality of DTD declarations. The schema file could be created and edited in any text editor or code editor, such as Vim, GNU Emacs, Visual Studio Code, Sublime Text, or any other editor.

Before annotation begins, you need to create a schema file for annotators. To demonstrate how to define an annotation schema file for MedTator, here we present a simple sample schema file for the COVID-19 vaccine adverse event annotation task. In addition, we also present more sample schema files in our repository. You can design you own schema file based on the existing files.

```
<!ENTITY name "COVID_VAX_AE">

<!-- #PCDATA makes an entity concept -->
<!ELEMENT AE ( #PCDATA ) >
<!ATTLIST AE certainty ( positive | negated | possible ) #IMPLIED "positive" >
<!ATTLIST AE comment CDATA "NA" >

<!ELEMENT SVRT ( #PCDATA ) >
<!ATTLIST SVRT severity ( mild | moderate | severe | NA ) #IMPLIED "NA" >
<!ATTLIST SVRT comment CDATA "NA" >

<!-- No #PCDATA makes a relation concept -->
<!ELEMENT LK_AE_SVRT EMPTY >
<!ATTLIST LK_AE_SVRT arg0 IDREF prefix="link_AE" #IMPLIED>
<!ATTLIST LK_AE_SVRT arg1 IDREF prefix="link_SVRT" #IMPLIED>
<!ATTLIST LK_AE_SVRT comment CDATA "NA" >

```

# Task Name

As shown in the first line of the above sample, the task name "COVID_VAXAE" is defined with the !ENTITY tag and the name of the task is in double quotes. 

```
<!ENTITY name "COVID_VAX_AE">
```

The task name will be used as the root tag element in the annotation XML file in the following annotation process. Therefore, if the task name is modified in the future, the old annotation files will NOT be opened by the new schema file due to the task name difference.

# Concept Name

The concept name is defined with the `!ELEMENT` tag. As shown in our sample schema, we defined three concepts of two types in this annotation task. 

We define two entity tags by indicating the `( #PCDATA )`. The first concept name `AE` is for the adverse event:

```
<!ELEMENT AE ( #PCDATA ) >
```

And the second concept `SVRT` is for the severity:

```
<!ELEMENT SVRT ( #PCDATA ) >
```

In addition, we define one relation concept `LK_AE_SVRT` for the relation of adverse event and severity by indicating the `EMPTY` in the schema.

```
<!ELEMENT LK_AE_SVRT EMPTY >
```

The concept name will be used in the annotation file as the XML tag name for annotations. So, the concept name could **NOT** be repeated in one annotation schema.

# Concept Attribute

Concept attribute is used to extend additional information for the annotated tags. You could add as many attributes as you need for the concept defined for a concept. For example, as shown in the sample schema, we defined two attributes (i.e., certainty and comment) for the `AE` concept:

```
<!ATTLIST AE certainty ( positive | negated | possible ) #IMPLIED "positive" >
<!ATTLIST AE comment CDATA "" >
```

The concept attribute is defined with the `!ATTLIST` tag, followed by the concept name, then the attribute name.

## Attribute types


# References

Stubbs,A. (2011) MAE and MAI: Lightweight Annotation and Adjudication Tools. In, Proceedings of the 5th Linguistic Annotation Workshop. Association for Computational Linguistics, Portland, Oregon, USA, pp. 129–133.

Rim, Kyeongmin (2016) MAE2: Portable Annotation Tool for General Natural Language Use. In, Proceedings of the 12th Joint ACL-ISO Workshop on Interoperable Semantic Annotation. Portorož, Slovenia.

