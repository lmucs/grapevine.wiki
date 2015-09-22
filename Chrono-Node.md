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
