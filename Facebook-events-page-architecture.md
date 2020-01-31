# Facebook events page architecture

> This document aims at providing a clearer understanding of how FB Event Page is built. This enables us to better understand how to parse it.

## Event grouping

You have three sets of event types in Facebook:

1. Upcoming events. They are regrouped in a `#upcoming_events_card` div.
1. Recurring events. They are regrouped in a `#recurring_events_card` div
1. Past events. They are regrouped in a `#past_events_card` div

### Screenshots

Upcoming events
![Upcoming events](https://i.imgur.com/ZsQRwcx.png)

Recurring events
![Recurring events](https://i.imgur.com/kltawMh.png)

Past events
![Past events](https://i.imgur.com/RkJtHmi.png)
