### Improve existing code-base

- nlp.py
   - Make self._children setting consistent across NLP/DomainProcessor vs. IntentProcessor. Number of classes should be loaded from metadata when using .load() and from the training data in case of .build()
- embedder_models.py
   - Improve error messages for installing extra [bert] when using a QuestionAnswerer [Issue #348](https://github.com/cisco/mindmeld/issues/348)
   - Create AutoEmbedderModel similar to AutoTextModel and AutoTaggerModel to resolve which model class name to use. Bring everything under ModelFactory (currently called AutoModel) with `model_type: {text, tagger, resolver, embedder}`
- containers.py
   - Get rid of sentence-transformers, code the same functionality using transformers repository. BertEmbedder needs to be updated using BertContainer and remove SentenceTransformersContainer. Mean pooling func can be applied in the BertEmbedder module itself once we get outputs from the BertContainerInstance
- question_answerers.py
   - Have a larger team discussion of the future of QA module should look like. Especially, given that we plan to ship Mindmeld as subpackages in future, do we want QA module to be a package in itself. In which case, `app_path` should no longer be a required argument and we should be able to dump any QA resource/data/models in a generic folder?
   - The current scenario is _all local_, meaning, all the pickled model files in native QA, embedder encodings cache in native as well as elasticsearch QA, any other data cache is all stored in an app's path. Although a single QA object can be used to query different app_namespaces as well as different indices, we still save all the dumps in the app_path, thereby necessitating app_path to be an important input argument. This can also lead to inconsistencies when using a single QA object across blueprints and specifically, resurfaces [Issue 219](https://github.com/cisco/mindmeld/issues/219).
- Docs
  - [ ] Move 'Using LSTM for Entity Recognition' docs to the folder of ['Working with the Entity Recognizer'  ](https://www.mindmeld.com/docs/userguide/entity_recognizer.html). Rename it to hint about using tensorflow in there?

### New features:
- Neural Models arsenal to MindMeld
   - [ ] [PR 325](https://github.com/cisco/mindmeld/pull/325) Adding deep neural networks support to MindMeld Phase-2
- QuestionAnswerer
   - Multilingual support (we currently offer only English support)
   - Reading comprehension style answer span identification feature (for strings data fields, we currently only support text matching feature). We can call existing classes as XxxRetriever and span identification as XxxReader classes.
   - Making 'filter' type of querying more robust: We currently execute all 'filter' queries in the same sequence as the input and our logical operation is 'and'. For e.g., in a flight booking app, if the developer specifies 'start_loc=...; end_loc=...' we essentially do 'start_loc=... and end_loc=...' but what if the developer wants to specify  'start_loc=... or end_loc=...' or 'start_loc=this or start_loc=that'.
   - Add 'time' and 'datetime' support in QA, we currently only support 'date'
   - Resolvers based QA supports more than one location field (identified based on input data format), but the Elasticsearch based one doesn't support!
   - Sorting based on text relevance score and the specified sort field is not done in resolver based QA. Mindmeld docs explain that its the case with Elasticsearch based QA.
- Miscellaneous Ideas
   - Coreference resolution? ([eg.1](https://github.com/huggingface/neuralcoref) [eg.2](https://rasa.com/docs/action-server/knowledge-bases/))
   - Automated dialogue state tracking
   - Dialogue-Context based nlp text classification for processing inputted query- can eliminate allow_ and disallow_nlp. Datasets: MultiWOZ
   - EntResolverClassifier vs. EntResolverMatcher; more intuitive that the former can use the dialogue context alongside BERT based models for cname classification. It is also possible we can research about adding context info to matchers itself and do some training based on some training data.



