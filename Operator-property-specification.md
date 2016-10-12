This document describes the properties for each operator in TextDB. It serves as the communication API of the operators and query plans between `TextDB-GUI` and `TextDB-Web`.

Author: Zuozhi Wang

```json

All operators mentioned below commonly have a required property: "attributes" and two optional properties: "limit" and "offset".

{
	"attributes" : "attr1_name, attr2_name, attr3_name",
	"limit" : "10 (this property is optional)",
	"offset" : "5 (this property is optional)"
}

Matcher operators:
{
	"operatorType" : "KeywordMatcher",
	"keyword" : "a_keyword",
	"matchingType" : "one of: [conjunction, phrase, substring]"
}

{
	"operatorType" : "DictionaryMatcher",
	"dictionary" : "dict_entry_1, dict_entry_2, dict_entry_3",
	"matchingType" : "one of: [conjunction, phrase, substring]"
}

{
	"operatorType" : "RegexMatcher",
	"regex" : "a_regex",
}

{
	"operatorType" : "FuzzyTokenMatcher",
	"query" : "a query of fuzzy token matcher",
	"thresholdRatio" : "0.8",
}

{
	"operatorType" : "NlpExtractor",
	"nlpType" : "one of: [Noun, Verb, Adjective, Adverb, NE_ALL, Number, Location, Person, Organization, Money, Percent, Date, Time] (case insensitive)",
}

{
	"operatorType" : "Join",
	"attributes" : "attr_name (join allows only 1 attribute)",
	"idAttribute" : "id_attr_name",
	"predicateType" : "one of [CharacterDistance] (There will be more in the future)",
	"distance (in the case of CharacterDistance)" : "10"
}

{
	"operatorType" : "Projection",
	"attributes" : "attr_1_name, attr_2_name"
}

Source Operators:
Keyword, Regex, FuzzyToken, and Dictionary have their corresponding source operator, which adds a another property of "dataSource".

{
	"operatorType" : "KeywordSource",
	"dataSource" : "data_source_name",
	"keyword" : "a_keyword",
	"matchingType" : "one of: [conjunction, phrase, substring]"
}
{
	"operatorType" : "DictionarySource",
	"dataSource" : "data_source_name",
	"dictionary" : "dict_entry_1, dict_entry_2, dict_entry_3",
	"matchingType" : "one of: [conjunction, phrase, substring]"
}

{
	"operatorType" : "RegexSource",
	"dataSource" : "data_source_name",
	"regex" : "a_regex"
}

{
	"operatorType" : "FuzzyTokenSource",
	"dataSource" : "data_source_name",
	"query" : "a query of fuzzy token matcher",
	"thresholdRatio" : "0.8",
}

Sink Operators:
{
	"operatorType" : "FileSink",
	"filePath" : "file_path"
}

{
	"operatorType" : "IndexSink",
	"indexPath" : "index_path",
	"indexName" : "name_of_index"
}


The JSON format representing the operator graph will be:
{
        "operators" : [
        {
                "operatorID" : "operator_1_id",
                "operator properties as mentioned above" : "some properties"
        },
        {
                "operatorID" : "operator_2_id",
                "operator properties as mentioned above" : "some properties"
        }
        ],
        "links" : [
        {
                "from" : "operator_1_id",
                "to" : "operator_2_id"
        }
        ]
}

```