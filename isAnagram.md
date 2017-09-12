```ts
//isAnagram

// Method 1
function isAnagram(s, t) {
  return s.split("").sort().join("") === t.split("").sort().join("");
}

// Method 2
function isAnagram(s, t) {
  if (s.length !== t.length) return false;

  var res = s.split("").reduce(function(compStr, value) {
    var index = compStr.indexOf(value);

    if (index > -1) {
      compStr = compStr.substring(0, index) + compStr.substring(index+1);
    }

    return compStr;
  }, t);

  return !res;
}

```