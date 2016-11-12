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
```
Message messagename
{
    string password;
}
```

Where string is the type password is the value.

A type can also be a complex declaration
```
Block NewType
{
    string a;
    uint8_t b;
}
```
This type called NewType have string and uint8_t inside it and is accessible using a and b respectively.

You can also define a data type that can contain any thing you specify in a single location.
```
Block A
{
    uint8_t data;
}
Block B
{
    uint8_t data;
}
Anyof MyType
{
    A a;
    B b;
}
```
This type called MyType can store either A or B by accessing a or b respectively but not both at the same time.

[  ] will be used to denotes group of elements. For example:
```
NewType manyElements[];
NewType sevenElements[7];
```
manyElements will be treated as a group of element. You can also specify the length of the grouped elements as in sevenElements.

A comment doesn't change the structure of the message.
```
// this is a single line comment

/** this
is
a multiline comment **/
```
PropertyTree Interface is composed of 23 messages which is described in ptree/interface/protocol.hpp.

Every message contains a header which tells the type of the the message, its size, and the message number.
```
Block Header
{
   uint8_t type;
   uint32_t size;
   uint32_t size;
}
```