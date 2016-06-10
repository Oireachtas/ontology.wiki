## [Debates](#debates)

The Official Report of Debates of the Dáil and Seanad (or debates for short), is published as XML based on the [Akoma Ntoso](http://akomantoso.org) schema. The fields used and their mapping to the Oireachtas ontology are set out below; refer to the [Akoma Ntoso OASIS technical specifications](http://docs.oasis-open.org/legaldocml/akn-core/v1.0/csprd01/) for more information.


### Debate URIs

```
http://oireachtas.ie/ie/ontology/debateRecord/{house}/{date}/{sub-part eId}
```
Where `house` is ``dail``, ``seanad`` or lowercase committee name, with spaces replaced by underscores. Date is the date of debate. The eId is the internally unique (ie, unique for that date) identifier for a sub-element of the debate file.

```
http://oireachtas.ie/ie/ontology/debateRecord/dail/2015-07-02/dbsect_3
http://oireachtas.ie/ie/ontology/debateRecord/committee_of_public_accounts/2014-03-03
```


### Akoma Ntoso

The version of Akoma Ntoso used is:

 ```
 http://docs.oasis-open.org/legaldocml/akn-core/v1.0/csprd01/part1-vocabulary/akn-core-v1.0-csprd01-part1-vocabulary.html
 ```


Debates are published in Akoma Ntoso XML using the ``debate`` subschema. Master XML files contains the debates in the Seanad, Dáil or Committee for a specified date.

XML files comprise two sections, `akn:meta`, which contains metadata for the debate, and `akn:debateBody`, which contains the text of the debate.

#### Metadata



|FRBR|Describes|
|-|-|
|FRBRWork/FRBRthis|Work (master) URI for debate|
|FRBRWork/FRBRdate|Date of debate|
|FBRWork/FRBRauthor|URI for house or committee holding debate in Oireachtas namespace|

|Voting|Describes|
|-|-|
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


|References|Describes|
|-|-|
|meta/references|Mapping to external entities (TLC entities)|
|references/TLCConcept|A class in the Oireachtas ontology|
|references/TLCEvent|An instance of OIR:BillEvent class|
|references/TLCPerson|An instance of OIR:Member class|
|references/TLCRole|An instance of OIR:Role class|
|references/*/@eId|Internally unique identifier of entity|
|references/*/@href|entity URI as Oireachtas namespace|
|references/*/@showAs|Human readable label of entity|


#### Debate Body

The body of the debate is described in a hierarchical structure whereby individual debates on a particular date are structured as `akn:debateSection` elements, in which are recorded the contributions and procedural formalities that took place during the debate.

Each `akn:debateSection`

|Akoma Ntoso|Oir Ontology|Example URI|
|-|-|-|
|akn:debate|oir:DebateRecord|
