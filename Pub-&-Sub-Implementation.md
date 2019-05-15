- Observer Pattern: A subject which maintains a list of observers and notifies them automatically of any state changes(calling one of their methods)

- Pub/Sub Pattern: In ‘Publisher-Subscriber’ pattern, senders of messages, called publishers, do not program the messages to be sent directly to specific receivers, called subscribers. There is a third component, called broker or message broker or event bus, which is known by both the publisher and subscriber, which filters all incoming messages and distributes them accordingly. 

![](https://cdn-images-1.medium.com/max/1600/1*NcicKEqwUaI8VEc-Ejk6Dg.jpeg)

**Implementation**
- Observer
```ts
var events = {
  events: {},
  on: function(eventName, fn) {
    if (!events[eventName]) {
      events[eventName] = [];
    }

    events[eventName].push(fn);
  },
  emit: function(eventName, data) {
    if (events[eventName]) {
      events[eventName].forEach(function(subscriberFn) {
        subscriberFn(data);
      });
    }
  },
  remove: function(eventName, fn) {
    if (this.events[eventName]) {
      for (var i = 0; i < this.events[eventName].length; i++) {
        if (this.events[eventName][i] === fn) {
          this.events[eventName].splice(i, 1);
          break;
        }
      };
  }
};
```