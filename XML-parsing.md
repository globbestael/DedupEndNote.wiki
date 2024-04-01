## DTDs
There are 2 DTDs in Clarivate's Knowledge Base: https://support.clarivate.com/Endnote/s/article/EndNote-XML-Document-Type-Definition?language=en_US
Only the EndNote_X1_X4_Web is used hereafter.

POJOs can be generated with JAXB's xjc program:

```
xjc -dtd -d generatedsrc -p edu.dedupendnote.domain.xml.endnote .\EndNote_X1_X4_Web.dtd
```
xjc from downloaded jaxrb-ri-4.0.3.zip at https://eclipse-ee4j.github.io/jaxb-ri/. TODO: Why does this only work in PowerShell?

However:
- EndNote XML output files can have elements not present in the DTD, e.g. 'alt-periodical' (with content comparable to 'periodical')
- EndNote XML output files have a far simpler structure than the DTD?
  - elements with an optional child element "style" do not use attributes or content, as in:
    ```
    <pages end="74" start="70"></pages>
    ```
  - elements with an optional child element "style" always use this child element 'style':
    ```
    <pages>
        <style face="normal" font="default" size="100%">70-74</style>
    </pages>
    ```
   - Styling in EndNote uses its own format, nicely not overlapping. With "green retention rate at 15" underlined, and "at 15 minutes" bold and italic, 
     has the following XML:
    ```
    <title>
    	<style face="normal" font="default" size="100%">Right hepatectomy for hepatocellular carcinoma in patients with an indocyanine </style>
    	<style face="underline" font="default" size="100%">green retention rate </style>
    	<style face="bold italic underline" font="default" size="100%">at 15</style>
    	<style face="bold italic" font="default" size="100%"> minutes</style>
    	<style face="normal" font="default" size="100%"> of 10% or higher</style>
    </title>
    ```
- Zotero XML output files use the same DTD but makes other choices.
   - According to https://forums.zotero.org/discussion/102844/export-to-endnote-xml-format, Zotero uses no child element 'style', and does not use the 
     attributes, but puts all data in the elements content'. E.g. "<pages>70-74</pages>". **TODO:** more examples
   - Zotero styling could be different (see https://github.com/zotero/translators/blob/4a8bd03064a56420dcfa0910791eba1b9447e99a/Endnote%20XML.js) 
    **TODO:** check

## First attempt: FasterXML

Use FasterXML instead of JAXB
- lighter
- reading incrementally large files is described: https://github.com/FasterXML/jackson-dataformat-xml

FasterXML cannot parse the EndNote XML files to the POJOs generated with xjc as is: several changes are necessary in these POJOs

- make a simplified EndNote DTD and a simplified Zotero DTD
- ??? do not use enhancement with XML output because DedupEndNote cannot guarantee that the styling will be kept with the enhanced content

### EndNote DTD, ...
- change the DTD:
  - 'PCDATA' removed if it is an alternative of 'style'
  - attributes removed if there is a style child element
  - added an element alt-periodical (copied from periodical)
- generate POJOs with:
   ```
   xjc -dtd -d generatedsrc -p edu.dedupendnote.domain.xml.endnote .\EndNote_X1_X4_Web_EndNotesubtype.dtd
   ```
- change POJOs:
  - 'javax.xml.bind' changed to 'jakarta.xml.bind'
  - rename Records and Record to EndnoteXmlRecord(s). Mind the faulty refactoring changes in the annotations (name = "records" is changed into name="endnotexmlrecords" etc)
  - prepend on all "protected String value" the annotation "@JacksonXmlText"
  - in (AltPeriodical) element "abbr-1" add the annotation "@JsonProperty("abbr-1")" because otherwise Jackson will not recognize the element. Strangely enough the child element "full-title" does not need this extra annotation. Is this a bug in Jackson: error when the character after the hyphen is a number?

#### Problem with output
The output file has NOT the same format as the input file, see e.g. the style element

Input:
```xml
<pages>
	<style face="normal" font="default" size="100%">278-285</style>
</pages>
```

Output:
```xml
<pages>
	<style>
		<color/>
		<face>normal</face>
		<font>default</font>
		<size>100%</size>179-192</style>
</pages>
```
***VERDICT:*** Do not use FasterXML for this

## Second attempt: JAXB
JAXB also cannot parse the XML files with the original DTD: elements with mixed content (TEXT and style element) are not parsed correctly.

Use also the EndNote DTD and Zotero DTD

### EndNote DTD, ...
- change the DTD:
  - 'PCDATA' removed if it is an alternative of 'style'
  - attributes removed if there is a style child element
  - added an element alt-periodical (copied from periodical)
- generate POJOs with:
   ```
   xjc -dtd -d generatedsrc -p edu.dedupendnote.domain.xml.endnote .\EndNote_X1_X4_Web_EndNotesubtype.dtd
   ```
- change POJOs:
  - 'javax.xml.bind' changed to 'jakarta.xml.bind'
  - rename Records and Record to EndnoteXmlRecord(s). Mind the faulty refactoring changes in the annotations (name = "records" is changed into name="endnotexmlrecords" etc)

### Zotero DTD, ...
- change the DTD:
  - 'style' removed if it is an alternative of 'PCDATA' ("(#PCDATA | style)*" changed to "(#PCDATA)")
  - removed element style
  - (NOT DONE YET: added an element alt-periodical (copied from periodical))
- generate POJOs with:
   ```
   xjc -dtd -d generatedsrc4 -p edu.dedupendnote.domain.xml.zotero .\EndNote_X1_X4_Web_Zoterosubtype.dtd
   ```
- change POJOs:
  - 'javax.xml.bind' changed to 'jakarta.xml.bind'
  - rename Records and Record to EndnoteXmlRecord(s). Mind the faulty refactoring changes in the annotations (name = "records" is changed into name="endnotexmlrecords" etc)
