We adopt the same annotation file format used by MAE (Stubbs, 2011; Rim, Kyeongmin, 2016) to save annotations. The annotations are saved in XML format file, which follows the settings defined in the schema file. The basic structure of the annotation XML file is as follows:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<TASK_NAME>
  <TEXT></TEXT>
  <TAGS></TAGS>
</TASK_NAME>
```

The annotation XML file has a root element named as the annotation task name. Within that root element, there are two elements, TEXT element and TAGS element. The TEXT element contains the raw text of a text file for annotation, which comes from the .txt file. The TAGS element contains all the tags annotated, with detailed attribute values (e.g., id, spans, text, etc.). The element names in the TAGS elements are defined in the sample schema, i.e., each concept name is used as an element name in the XML file.


For example, using the sample schema file, we annotate a text file `pain_10.txt`, which looks like the following:

```text
A spontaneous report was received from a consumer concerning a 78 years old male patient, who received Moderna's COVID-19 vaccine (mRNA-1273) and experienced terrible pain on the left side of his upper body, it hurt so much, blood clot in his left and right lung and blood clots in right groin.
```
