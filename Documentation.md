## Creating a database
```javascript
let db = new DB("testDB");
```


## Opening db
```javascript
let db = new DB("testDB");
db.open("testStore").then(() => {
//do stuff
}).catch(err => {
    console.error(err);
});
```

## Adding data
```javascript
let db = new DB("testDB");

db.open("testStore").then(() => {
    db.add("testStore", { id: 1, name: "John Doe", age: 30 }).then(()=> {
//do stuff
    });
}).catch(err => {
    console.error(err);
});
```
## Retrieving data
```javascript
let db = new DB("testDB");

db.open("testStore").then(() => {
    db.add("testStore", { id: 1, name: "John Doe", age: 30 }).then(()=> {
        db.getData("testStore", 1).then(data => {
            console.log("Retrieved Data:", data);
        });
    });
}).catch(err => {
    console.error(err);
});
```