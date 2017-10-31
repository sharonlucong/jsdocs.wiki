简单的例子：
```ts
var cache = {};
function loadSong(id, callback) {
    if(!cache[id]) {
        cache[id] = $.post('/songs', { 'id': id }).promise();
    } 
    cache[id].done(callback);
}
```

