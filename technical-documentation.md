# Technical documentation

> This document aims at providing a better insight as to how this application works.

## Events object structure

```javascript
events: {
    [{
        pageTitle: String,
        events: [
            eventTitle: String,
            eventDescription: String,
            eventLink: String,
            eventDates: Array
        ],
        [...]
    }, {
        ...
    }]
}
```
