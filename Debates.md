# [Debates](#debates)

1. [FRBR Metadata](frbr)
2. [Voting Metadata](voting)
3. [TLC Metadata](tlc)
4. [Debate Body](debate-body)
5. [Preface](debate-preface)
6. [Debate Sections](debate-sections)
7. [Headings](heading)
8. [Summary](summary)
9. [Questions and Answers](questions)
10. [Speeches](speech)
11. [Paragraphs](paragraphs)
12. [Entity](entity)
13. [Table](table)
14. [Division](division)
15. [Roll Call](roll-call)

Debates refer to the oral deliberations held by Members of the Oireachtas in the Dáil, Seanad or a committee of one of the Houses. For the most part debates are held in public session but committee debates may be private. Public debates are recorded on video and audio, as well as reported, or transcribed, in text form. While this page deals mainly with an ontology for textual representations of debates, the metadata elements of the ontology are applicable to multi-media formats also.

The textual representations of debates are transcribed and lightly edited for the Official Report of Debates of the Dáil and Seanad (or `report` for short). The report is published as XML based on the [Akoma Ntoso](http://akomantoso.org) schema. The fields used and, where relevant, their mapping to the Oireachtas ontology are set out below; refer to the [Akoma Ntoso OASIS technical specifications](http://docs.oasis-open.org/legaldocml/akn-core/v1.0/csprd01/) for more complete documentation.






## Akoma Ntoso

The version of Akoma Ntoso used is:

 ```
 http://docs.oasis-open.org/legaldocml/akn-core/v1.0/csprd01/part1-vocabulary/akn-core-v1.0-csprd01-part1-vocabulary.html
 ```


Debates are published in Akoma Ntoso XML using the ``debate`` subschema. Master XML files contains the debates in the Seanad, Dáil or Committee for a specified date.

XML files comprise two sections, `akn:meta`, which contains metadata for the debate, and `akn:debateBody`, which contains the text of the debate.


### [Metadata](#metadata)

**Note on path element descriptions**

In the following tables, element paths are denoted as `parent/child`. For brevity, only the immediate parent of an element is shown. Attributes are denoted by an `@` symbol.

### [FRBR metadata](#frbr)

Akoma Ntoso uses the FRBR ontology to describe document life cycles. For debates XML, the FRBR lifecycle comprises `FRBRWork`, `FRBRExpression` and `FRBRManifestation`. These map to the Oireachtas ontology as follows:


| Akoma Ntoso| Oireachtas ontology| Describes|
|----------|---------|--------|
| FRBRWork | RDA:Work | A debate as a distinct (collective) intellectual creation |
| FRBRExpression | RDA:Expression | Representation of a debate as text, video or audio |
| FRBRManifestation | RDA:Manifestation | The physical embodiment of a debate in electronic or other form|


FRBR attributes in debates XML are as follows:

|  FRBR  |  Describes  |
|----------|---------|
| identification/FRBRWork| FRBR Work elements|
| identification/FRBRExpression| FRBR Expression elements |
| identification/FRBRManifestation| FRBR Manifestation elements |
| FRBRuri/@value |  Work (master) IRI for debate document |
| FRBRthis/@value| IRI for specific component of document, if retrieved as fraction of document |
| FRBRWork/FRBRdate/@date |Date debate was held |
| FBRWork/FRBRauthor/@href | URI for house or committee holding debate in Oireachtas namespace |


#### FRBR IRIs

The IRIs identifying FRBR elements follow the Akoma Ntoso naming convention. Currently, only the features described below are used.

FRBRWork IRIs take the following pattern:

For `FRBRWork/FRBRuri/@value`:

```
http://oireachtas.ie/akn/ie/ontology/debateRecord/{house}/{date}
http://oireachtas.ie/akn/ie/ontology/debateRecord/committee_of_public_accounts/2014-03-03
```

For `FRBRWork/FRBRthis/@value`

```
http://oireachtas.ie/akn/ie/ontology/debateRecord/{house}/{date}/{main or optional sub-part eId}
http://oireachtas.ie/akn/ie/ontology/debateRecord/dail/2015-07-02/dbsect_3
```

Where `house` is `dail`, `seanad` or lowercase committee name, with spaces replaced by underscores. Date is the date of debate. The eId is the internally unique (ie, unique for that date) identifier for a sub-element of the debate file. If the entire document is being retrieved, rather than a sub-component, it is identified as `main`, eg:

```
http://oireachtas.ie/akn/ie/ontology/debateRecord/dail/2015-07-02/main
```


FRBRExpression IRIs extend FRBRWork IRIs with the following pattern:


- For `FRBRExpression/FRBRuri/@value`:


```
<FRBRWork-URI>/{lang}
http://oireachtas.ie/akn/ie/ontology/debateRecord/committee_of_public_accounts/2014-03-03/mul
```

- For `FRBRExpression/FRBRthis/@value`:


```
<FRBRWork-URI>/{lang}/{main or optional sub-part eId}
http://oireachtas.ie/akn/ie/ontology/debateRecord/committee_of_public_accounts/2014-03-03/mul/dbsect_3
```

Where {lang} is language used to transcribe the debate in a three letter code corresponding to ISO 639-2 alpha-3. The main codes used are as follows (as it is usually not possible to determine where Irish is spoken in a debate, the most common identifier `mul`):

| Code | Describes |
|----|----|
| mul | Multiple languages |
| eng | English |
| gle | Irish |


FRBRManifestation IRIs extend FRBRExpression IRIs by the addition of the relevant file format.

```
<FRBRWork-URI>/{lang}/main.xml
http://oireachtas.ie/akn/ie/ontology/debateRecord/committee_of_public_accounts/2014-03-03/mul/main.xml
```

### [Voting metadata](#voting)

| Voting | Describes |
|------|----------|
|analysis/parliamentary/voting|Summary information on divisions (votes)|
|voting/@eId|Internally unique id, begins with `vote_`|
|voting/@href|eId in which proposal was put|
|voting/@outcome|Either `#carried` or `#lost`, (refers to voting vocab)|
|voting/@refersTo|eId for subject(proposal) of vote, either internal or OIR:BillEvent|
|voting/count|Summary of aggregate votes cast for or against a proposal|
|eId|Format vote_{n}-count_{n}|
|count/@refersTo|Whether count refers to votes in support(`#ta`) or against(`#nil`)|
|count/@value|Count of votes cast in category|
|count/@qty|refers to eId in which vote count is recorded|


### [Top Level Class Metadata](tlc)

|References|Describes|
|-----------|-----------------|
|meta/references|Mapping to external entities (TLC entities)|
|references/TLCConcept|A class in the Oireachtas ontology|
|references/TLCEvent|An instance of OIR:BillEvent class|
|references/TLCPerson|An instance of OIR:Member class|
|references/TLCRole|An instance of OIR:Role class|
|references/*/@eId|Internally unique identifier of entity|
|references/*/@href|entity URI as Oireachtas namespace|
|references/*/@showAs|Human readable label of entity|



## [Debate Body](#debate-body)

The body of the debate is described in a hierarchical structure with a preface followed by individual debates on a particular date structured as `debateSection` elements, recording the contributions and procedural formalities that took place during the debate.

### [Debate Preface](#debate-preface)

The preface section presents human readable information relating to the title, author, status and generative date of the debate, contained in a series of `block` elements, as follows:

| block | Describes |
|-----|-----|
|block[@name='title_ga']/docTitle| Irish title of document |
|block[@name='title_en']/docTitle| English title of document |
|block[@name='proponent_en (ga)']/docProponent| Creator of document, in English (Irish)
|block[@name='status_en(ga)']/docStatus| Status of document, in English (Irish)|
|block[@name='date_en(ga)']/docDate| Generative date of document, in English (Irish)|

### [Debate Sections](#debate-sections)

A `debateSection` contains a debate if its `name` attribute is "prelude", "debate", "questions", "privateNoticeQuestion" or `writtenAnswers`.  The children of a `debateSection` are:

- [speech](speech)
- [summary](summary)
- [debateSection](vote) if its `name` attribute is "division"
- [table](table)
- [rollCall](rollCall)
- [question](question-answer)
- [answer](question-answer)
- A nested debateSection containing a debate.

A `debateSection` refers to a division (vote) if its `name` is `division`, `ta` or `nil` . A debateSection with a `name` value of `prelude` contains the prelude to a day's debate (including the attendance list (`rollCall`) in the case of committees). A


|Akoma Ntoso|Describes|
|----------|-------|-------------|
|debate|The debate on a specific date in a named house or committee|
|debateBody/debateSection|A debate on a specific topic|
|debateSection/@eId|Internally unique identifier, begins with `dbsect_`|
|debateSection/@refersTo|For debates on Bills, refers to OIR:BillEvent or OIR:BillResource|
|debateSection/@name|One of `debate`, `question`, `questions`|

### [Heading](#heading)

|Akoma Ntoso|Describes|
|----------|-------|-------------|
|debateSection/heading|The heading for the debate|
|heading/recordedTime|Inline element containing xsd:dateTime|


### [Summary](#headings)

|Akoma Ntoso|Describes|
|----------|-------|-------------|
|debateSection/summary|Summaries of procedural or other incidents|
|summary@eId|Internally unique, starts with "sum_"|
|summary/@title|Used where summary refers to a vote outcome or TLCEvent (to do: summary vocab)|
|summary/@class|Style markup - either center or indent_{n}|
|summary/i, summary/b, summary/u| italicise, bold and underline, respectively|

### [Questions and Answers](#questions)


### [Speech](#speech)

|Akoma Ntoso|Describes|
|----------|-------|-------------|
|debateSection/speech|A contribution by a Member or a witness|
|speech/@eId|Internally unique, begins with "spk_"|
|speech/@by|Reference to TLCPerson eId for speaker|
|speech/@as|Optional - refers to TLCRole for speaker role, eg, Taoiseach|
|speech/from|The handle for a speaker as published|
|  |  |
|from/recordedTime|Inline element containing xsd:dateTime|
|  |  |
|speech/p|A paragraph in a speech, containing text of the speech|

### [Paragraph](#para)

|Akoma Ntoso|Describes|
|----------|-------|-------------|
|p/@eId|Internally unique identifier, starts with `para_`|
|p/@class|Style markup - either center or indent_{n}|
|p/i, p/b, p/u| italicise, bold and underline, respectively|


### [Entity](#entity)

|Akoma Ntoso|Describes|
|----------|-------|-------------|
|summary/entity|Inline element referring to OIR:BillEvent where this is subject of summary|
|p/entity|Inline element referring to OIR:BillEvent where this is subject of paragraph|
|entity/@refersTo|Internal reference to TLCEvent/@eId|
|entity/@name|Type of entity (to do: entity vocab)|

### [Table](#table)

### [Division](#division)

### [Roll Call](#roll-call)
