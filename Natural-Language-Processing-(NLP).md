# Open Source NLP's (info from [opensource-nlp-tools](http://opensource.com/business/15/7/five-open-source-nlp-tools))
### Things in bold are top resources

1. **[Stanford's Core NLP Suite](http://nlp.stanford.edu/software/corenlp.shtml)** - A GPL-licensed framework of tools for processing English, Chinese, and Spanish. Includes tools for tokenization (splitting of text into words), part of speech tagging, grammar parsing (identifying things like noun and verb phrases), named entity recognition, and more. Once you've got the basics, be sure to check out the other projects from the same group at Stanford.
2. **[Natural Language Toolkit](http://www.nltk.org/)** - If your language of choice is Python, then look no further than NLTK for many of your NLP needs. Similar to the Stanford library, it includes capabilities for tokenizing, parsing, and identifying named entities as well as many more features.
3. **[Twitter-NLP for Events](https://github.com/aritter/twitter_nlp)** - Users of Social Networking sites frequently discuss events which will occur in the near future. By annotating Named Entities and resolving temporal expressions (for example "next Friday"), we are able to automatically extract a calendar of popular events occurring in the near future from Twitter.    [Check out Demo](http://statuscalendar.com/)

4. [Apache Lucene and Solr](http://lucene.apache.org/) While not technically targeted at solving NLP problems, Lucene and Solr contain a powerful number of tools for working with text ranging from advanced string manipulation utilities to powerful and flexible tokenization libraries to blazing fast libraries for working with finite state automatons. On top of it all, you get a search engine for free!
5. [Apache OpenNLP](http://opennlp.apache.org/) Using a different underlying approach than Stanford's library, the OpenNLP project is an Apache-licensed suite of tools to do tasks like tokenization, part of speech tagging, parsing, and named entity recognition. While not necessarily state of the art anymore in its approach, it remains a solid choice that is easy to get up and running.
6. [GATE and Apache UIMA](https://gate.ac.uk/) As your processing capabilities evolve, you may find yourself building complex NLP workflows which need to integrate several different processing steps. In these cases, you may want to work with a framework like GATE or UIMA that standardizes and abstracts much of the repetitive work that goes into building a complex NLP application.

# "Free" NLP API Services

1. [Meaning Cloud](https://www.meaningcloud.com)

# Book Resources

1. _FREE BOOK_ **[_Natural Language Processing with Python_](http://www.nltk.org/book_1ed/)** by Steven Bird, Ewan Klein, and Edward Loper is the definitive guide for NLTK, walking users through tasks like classification, information extraction and more.
2. Written by Drew Farris, Tom Morton and yours truly, [_Taming Text_](http://www.manning.com/ingersoll/) is aimed at programmers getting started in NLP and Search. Each chapter explains the concepts behind functionality like search, named entity recognition, clustering, and classification. Each chapter also shows working examples using well-known open source projects.
3. If academic rigor is what you are looking for, Christoph Manning and Hinrich Schütz's [_Foundations of Statistical Natural Language Processing_](http://nlp.stanford.edu/fsnlp/) is great place to start. It not only explains the concepts behind many of the techniques of NLP, but provides the math to back it up.

# Implementation Ideas

We're unlikely to find a single API that will extract all relevant information from the data. We might have a pipeline of different, specialized APIs to extract information. For example, we could run text through dateutil, a python library which extracts dates, and then pass it to meaningcloud, which will produce tags such as food or sports. Doing this will ensure we find more data, although it's possible to have discrepancies in the extracted data.

# Evaluations of Different APIs
### dateutil - python date parser

dateutil is a Python library that extracts dates from strings. 
Usage:
``` python
from dateutil.relativedelta import *
from dateutil.easter import *
from dateutil.rrule import *
from dateutil.parser import *
from datetime import *
date = parse("String with some date like Wednesday Sep 16 at 5pm", fuzzy=True)
```

Unfortunately, if we have multiple dates, we only keep the last one:

```python
>>> mydate = parse("tonight at 7pm and tomorrow at 10am and Wednesday Sept 16, 2015 at 2pm", fuzzy=True)
>>> mydate
datetime.datetime(2015, 9, 16, 14, 0)
```

Pros: 
* Can extract dates from strings

Cons:
* Only finds one date at a time