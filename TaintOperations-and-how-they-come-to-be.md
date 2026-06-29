### URL
```javascript
let u = new URL(String.tainted("https://foo.com?a=b#xxx"));
```

### URLParams(key)

```javascript
let ts = String.tainted("foo");
let ts2 = String.tainted("bar");
let u = new URL("https://foo.com");
u.searchParams.append(ts, ts2);
// To read:
u.searchParams.keys().next().value.taint
```

### URLParams(value)

```javascript
let ts = String.tainted("foo");
let ts2 = String.tainted("bar");
let u = new URL("https://foo.com");
u.searchParams.append(ts, ts2);
// To read, adds URLSearchParams.get to the flow:
u.searchParams.get("foo").taint 
```

### URLSearchParams.get
```javascript
let ts = String.tainted("foo");
let ts2 = String.tainted("bar");
let u = new URL("https://foo.com");
u.searchParams.append(ts, ts2);
u.searchParams.get("foo").taint 
```

### URLSearchParams.getAll
```javascript
let ts = String.tainted("foo");
let ts2 = String.tainted("bar");
let u = new URL("https://foo.com");
u.searchParams.append(ts, ts2);
u.searchParams.getAll("foo").taint 
```

### URLHelper.Serialize
```javascript
let ts = String.tainted("foo");
let ts2 = String.tainted("bar");
let u = new URL("https://foo.com");
u.searchParams.append(ts, ts2);
u.searchParams.toString().taint 
```
