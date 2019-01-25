### What is JSON (Javascript Object Notation)?
 - Lightweight data-interchange format
 - Based on Javascript
 - Easy to read/write and understand

### What are the datatypes supported by JSON?

 - Number: any number without quotes. There is no difference between int and floats.
 - String: Unicode characters enclosed in double quotes
 - Boolean: true / false
 - Array: Ordered List of 0 or more values
 - Object: Unordered collection of key/value pairs
 - Null: empty value

### Rule Syntax
 - Uses key/value pair  - {"name":"Abirami"}
 - Uses double quotes around KEY and VALUE
 - MIME type is "application/json'
 - **JSON is not equivalent to JavaScript object**

```
// JavaScript object
var person = { name:"Tani", age: 35}

// JSON object
var person = { "name":"Tani", "age": 35}
```

### Convert from Javascript to JSON
```
var personJson = JSON.stringify(person)
```

### Convert from JSON string to Javascript objecct
```
car person = JSON.parse(personJson);
```

### Accessing JSON properties
```
var person = 
{
  name:"Tani",
  age: 10,
  address: 
  {
    street:"1/171 Akkarai kadu",
    line1:"Akkarai kadu, Sitheri PO, Attur TK, SALEM DT - 636101"
  }
  childern:["Taneesh son", "Tannesh daughter"]
}

Access Members
console.log(person.name);
console.log(**person.address.street**)
console.log(person.childern[0])
```

Reference: https://www.youtube.com/watch?v=wI1CWzNtE-M

Javascript best practice: https://www.youtube.com/watch?v=Mus_vwhTCq0