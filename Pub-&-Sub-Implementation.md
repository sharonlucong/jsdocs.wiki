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

- Pub/Sub
```ts
var pubsub = {};

(function(q){
var topics = {};
var uid = -1;

q.subscribe = function(topic, fn) {
  if (topics[topic] != null) {
    topics[topic] = [];
  }

  var token = (++uid).toString();
  topics[topic].push({
    token: token,
    fn: fn
  });

  return token;
};

q.publish = function(topic, data){
  if (!topics[topic]) {
    return false;
  }

  setTimeout(function(){
    topics[topic].forEach(function(subscriber) {
       subscriber.fn(data);
    });
  }, 0);
  
  return true;
};

q.unsubscribe = function() {
        for (var m in topics) {
            if (topics[m]) {
                for (var i = 0, j = topics[m].length; i < j; i++) {
                    if (topics[m][i].token === token) {
                        topics[m].splice(i, 1);
                        return token;
                    }
                }
            }
        }
        return false;
};

})(pubsub)

```