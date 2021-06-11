### Nits:
- Move 'Using LSTM for Entity Recognition' docs to the folder of ['Working with the Entity Recognizer'  ](https://www.mindmeld.com/docs/userguide/entity_recognizer.html)

### New features:
- QuestionAnswerer
   - Multilingual support (we currently offer only English support)
   - Reading comprehension style answer span identification feature (for strings data fields, we currently only support text matching feature)
   - Making 'filter' type of querying more robust: We currently execute all 'filter' queries in the same sequence as the input and our logical operation is 'and'. For e.g., in a flight booking app, if the developer specifies 'start_loc=...; end_loc=...' we essentially do 'start_loc=... and end_loc=...' but what if the developer wants to specify  'start_loc=... or end_loc=...' or 'start_loc=this or start_loc=that'.
   - Add 'time' and 'datetime' support in QA, we currently only support 'date'
   - Resolvers based QA supports more than one location field (identified based on input data format), but the Elasticsearch based one doesn't support!
   - Sorting based on text relevance score and the specified sort field is not done in resolver based QA. Mindmeld docs explain that its the case with Elasticsearch based QA.



