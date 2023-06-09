##  **J**ava**S**cript **O**bject **N**otation (JSON)

JSON is a data representation technique.

JSON is a lightweight data interchange format commonly used for representing structured data. It is widely used in web development and API communication. JSON data is represented in a simple and human-readable format that is easy to parse and generate.

### JSON Data Types
JSON represents data as key-value pairs, similar to objects in JavaScript. It supports below data types.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

Data Type | Example
-- | --
Strings | “Hello World“
Numbers | 1, 1.2, -20, 1.2e10
Booleans | true/false
null | null
Arrays | [1, 2, 3], [“Hello“,  “World“]
Objects | {"key":"value"} {"age":30}

</html>

**Anything in JSON is a valid JavaScript.**

### Syntax 
JSON syntax is derived from JavaScript object notation. It uses curly braces **```{}```** to define objects and square brackets **```[]```** to define arrays. Key-value pairs are separated by a colon **```:```** and individual items are separated by commas **```,```**.

### Example 
Below is an example of a simple JSON object representing a person's information:

```json
{
  "name": "John Doe",
  "age": 30,
  "email": "johndoe@example.com",
  "isStudent": false,
  "hobbies": ["reading", "playing guitar", "running"],
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "country": "USA"
  }
}
```

Above example represents a JSON object of complex custom object which has attributes as below.

**name** of type string with value **"John Doe"**\
**age** of type number with value **30**\
**isStudent** of type **boolean** with value **false**\
**hobbies** is of **type array** which has values **"reading", "playing guitar", "running"**\
**address** is of custom **object type** which has the bellow attributes.\
**street** of type **string** with value **"123 Main St"**\
**city** of type **string** with value **"New York"**\
**country** of type **string** with value **"USA"**


### Usage
JSON is widely used in various contexts, such as:

Data interchange between client and server in web applications\
Configuration files for applications and services\
Storing and transmitting structured data in APIs\
Storing and exchanging data in NoSQL databases

### Parsing and Generating JSON

Most of the programming languages provides the functionality to parse the JSON string to object and Object to JSON string.

For example(e.g.), in JavaScript, you can use below methods.

```JavaScript
JSON.parse(json_str) -- To parse a JSON string into an JavaScript object.
JSON.stringify(js_object) -- To generate a JSON string from a JavaScript object.
```

### Examples in JavaScript

**JSON.stringify()** is a method in JavaScript that converts a JavaScript object or value to a JSON string. It serializes the object or value, converting its properties and values into a string representation in the JSON format.

Here's an example usage of JSON.stringify():

```JavaScript
const obj = { name: 'John', age: 25, city: 'New York' };
const jsonString = JSON.stringify(obj);

console.log(jsonString);
// Output: {"name":"John","age":25,"city":"New York"}
```

In this example, the obj JavaScript object is serialized using JSON.stringify(), resulting in a JSON string representation of the object.


**JSON.parse()** is a method in JavaScript that parse JSON string to JavaScript object. To deserialize a JSON string back into a JavaScript object, you can use the JSON.parse() method.


```JavaScript 
const jsonString = '{"name":"John","age":25,"city":"New York"}';
const obj = JSON.parse(jsonString);

console.log(obj);
// Output: { name: 'John', age: 25, city: 'New York' }
```

In this example, the JSON string jsonString is deserialized using JSON.parse(), resulting in a JavaScript object representation of the JSON data.

