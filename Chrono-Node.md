This page has information on how to use [Chrono-Node](https://github.com/wanasit/chrono).

`parse()` returns an array of ParsedResults. Since most posts will have zero or one events, the array that is returned will be empty or have a single element in most cases.

```
> myDate = chrono.parse('We will have pizza from 3-6pm tomorrow afternoon!');
[ { ref: Tue Sep 22 2015 10:21:39 GMT-0700 (PDT),
    index: 19,
    text: 'from 3-6pm tomorrow',
    tags: 
     { ENCasualDateParser: true,
       ENTimeExpressionParser: true,
       ENMergeDateAndTimeRefiner: true },
    start: { knownValues: [Object], impliedValues: [Object] },
    end: { knownValues: [Object], impliedValues: [Object] } } ]
```

## Issues With Chrono

1. In the following example, Chrono will parse the single event into two separate events because of the period.
``` javascript
> myDate = chrono.parse("Next Sat. from 11:30-1:30, join LMU\'s second annual Community Open House! RSVPs are encouraged at community@lmu.edu http://t.co/JIZwsotDVZ")
[ { ref: Tue Sep 22 2015 10:58:04 GMT-0700 (PDT),
    index: 0,
    text: 'Next Sat',
    tags: {},
    start: { knownValues: [Object], impliedValues: [Object] } },
  { ref: Tue Sep 22 2015 10:58:04 GMT-0700 (PDT),
    index: 10,
    text: 'from 11:30-1:30',
    tags: { ENTimeExpressionParser: true },
    start: { knownValues: [Object], impliedValues: [Object] },
    end: { knownValues: [Object], impliedValues: [Object] } } ]
```

However, if we remove the period from Sat., we get the single event we desire.

``` javascript
> myDate = chrono.parse("Next Sat from 11:30-1:30, join LMU\'s second annual Community Open House! RSVPs are encouraged at community@lmu.edu http://t.co/JIZwsotDVZ")
[ { ref: Tue Sep 22 2015 11:03:06 GMT-0700 (PDT),
    index: 0,
    text: 'Next Sat from 11:30-1:30',
    tags: 
     { ENTimeExpressionParser: true,
       ENMergeDateAndTimeRefiner: true },
    start: { knownValues: [Object], impliedValues: [Object] },
    end: { knownValues: [Object], impliedValues: [Object] } } ]
```

We could process the string before passing it to Chrono, removing . from abbreviations.