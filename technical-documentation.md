# Technical documentation

> This document aims at providing a better insight as to how this application works.

## Events object structure

```javascript
events: {
    [{
        pageTitle: String,
        recurringEvents: [
            eventTitle: String,
            eventDescription: String,
            eventDates: Array
            eventLink: String,
        ],
        pastAndUpcomingEvents: [
            eventTitle: String,
            eventDates: Array
            eventLink: String,
    }, {
        ...
    }]
}
```
