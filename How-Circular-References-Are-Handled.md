Have you ever used a serializer and discovered there are three "states" for circular references?  Usually classified by an enumeration (the close cousin of [booleanitis](https://softwareengineering.stackexchange.com/questions/147977/is-it-wrong-to-use-a-boolean-parameter-to-determine-behavior) -- in fact, there are _no_ `enum`'s used in EXSv2):

- Ignore ([wat?](https://www.youtube.com/watch?v=MCn9lL94sxQ))
- Handle
- Throw

The first one is a head-scratcher.  Since we are talking about a perpetual, endless loop, why would you want to enable this scenario without fail?  Or,if you are going to ignore this property altogether, why provide a special case for a configuration that should be allowed for _every_ member (ala `IgnoreMemberAttributre` or our `Ignore` call)?

Upon analysis there are only two states here: throw or collect the data.  By default, ExtendedXmlSerializer throws as it is the most performant and also allows the user to know that something special is occurring in their object graph.

The use of `EnableReferences` allows them to collect their object graph and continue meaning serialization.

More information around this process can be found here:
https://github.com/wojtpl2/ExtendedXmlSerializer/issues/202