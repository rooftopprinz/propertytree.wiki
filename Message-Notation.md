# Message Notation

I will be describing a message using a notation. There are 4 elements of this notation namely the keyword, identifier, type and comment.

A keyword will be used to describe the start of a message definition, complex type definition, and built-in type. There will will be 5 keywords you need to remember.
Namely,
* **Message** - indicates a message block
* **Block** - a complex data type declaration that defines a physically grouped list of variables to be placed under one name in a block
* **Anyof** - a special data type available in that allows to store different data types in the same memory location.

The message name appear directly after the Message keyword. After the name, you will see body of the message enclosed inside a pair of curly brackets. A message name is an identifier.

A type is describe what the value is. These are the example of types:
* **uint8_t** - 1 octets unsigned data.
* **uint32_t** - 4 octets unsigned data.
* **string** - a null terminated character string.

The field definition defines the content of the message. It is composed of type-value pair.
`Message messagename`
`{`
 `string password;`
`}`
