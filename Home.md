### Improve existing code-base

- [ ] embedder_models.py
   - Improve error messages for installing extra [bert] when using a QuestionAnswerer [Issue #348](https://github.com/cisco/mindmeld/issues/348)
   - Create AutoEmbedderModel similar to AutoTextModel and AutoTaggerModel to resolve class name to use.
   - Bring everything under ModelFactory (currently called AutoModel) with `model_type: {text, tagger, resolver, embedder}`
- [ ] Get rid of sentence-transformers, code the same functionality using transformers repository
   - BertEmbedder needs to be updated using BertContainer and remove SentenceTransformersContainer
   - Mean pooling func can be applied in the BertEmbedder module itself once we get outputs from the bertContainerInstance
- Docs
  - [ ] Move 'Using LSTM for Entity Recognition' docs to the folder of ['Working with the Entity Recognizer'  ](https://www.mindmeld.com/docs/userguide/entity_recognizer.html). Rename it to hint about using tensorflow in there?

### New features:
- Neural Models arsenal to MindMeld
   - [x] [PR 325](https://github.com/cisco/mindmeld/pull/325) Adding deep neural networks support to MindMeld Phase-2
- QuestionAnswerer
   - Multilingual support (we currently offer only English support)
   - Reading comprehension style answer span identification feature (for strings data fields, we currently only support text matching feature)
   - Making 'filter' type of querying more robust: We currently execute all 'filter' queries in the same sequence as the input and our logical operation is 'and'. For e.g., in a flight booking app, if the developer specifies 'start_loc=...; end_loc=...' we essentially do 'start_loc=... and end_loc=...' but what if the developer wants to specify  'start_loc=... or end_loc=...' or 'start_loc=this or start_loc=that'.
   - Add 'time' and 'datetime' support in QA, we currently only support 'date'
   - Resolvers based QA supports more than one location field (identified based on input data format), but the Elasticsearch based one doesn't support!
   - Sorting based on text relevance score and the specified sort field is not done in resolver based QA. Mindmeld docs explain that its the case with Elasticsearch based QA.



