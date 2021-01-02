JTOK works by parsing a json string into _tokens_. The token data structure is _insertative_ - it references indices in the serialized json string.

#### TOKEN PROPERTIES ####

Fundamentally, a token is characterized by the following fields:
- Its json string. This is the (nul-terminated) json sstring that the token's properties insert into
- Its type [ STRING / PRIMITIVE / OBJECT / ARRAY ]
- Its start index. This is the string index of the json string at which the token starts.
- Its end index. This is the index of the json string at which the token ends.
- Its parent index. This is the index of the token's parent in the allocated token pool
- Its size. This is the number of child tokens that have this token as a parent
- Its sibling. This is the index of the NEXT token that shares the same parent.

#### JSON STRING INSERTION ####

Tokens are character

#### TOKEN TYPES ####
Tokens can be one of four types:
- JTOK_STRING
- JTOK_PRIMITIVE
- JTOK_OBJECT
- JTOK_ARRAY

##### STRING TOKENS #####

A string token is any sequence of non-escape characters surrounded by quotes

##### PRIMITIVE TOKENS #####

##### OBJECT TOKENS #####

##### ARRAY TOKENS #####

The top level token (token 0) is always an object if the string is a valid json object.

#### TOKENIZATION EXAMPLES ####

Example json string: { "key1" : "hello", "key2" : "world}

token1 : { "key1" : "hello", "key2" : "world} <br/>
type = object <br/>
start = 0 <br/>
end = 36 <br/>
size = 2 <br/>
parent = -1 <br/>
sibling = -1 <--- top level objects have no parent and so therefore have no sibling <br/>

token 2: key1 <br/>
type = string <br/>
start = 3 <br/>
end = 7 <br/>
size = 1 <br/>
parent = 0 <-- this is index of token1 <br/>
sibling = 3 <--- this is index of "key2" token <br/>

token 3: hello <br/>
type = string <br/>
start = 12 <br/>
end = 17 <br/>
size = 0 <br/>
parent = 1 <--- This is index of "key1" token <br/>
sibling = -1 <--- values do not have siblings because key : value pairs are a 1 : 1 map <br/>

token 4: key2 <br/>
type = string <br/>
start = 22 <br/>
end = 26 <br/>
size = 1 <br/>
parent = 0 <--- This is index of the top level object token <br/>
sibling = -1 This is the last child token of the top level object <br/>

token 5: world <br/>
type = string <br/>
start = 31 <br/>
end = 36 <br/>
parent = 3 <--- index of "key2" token <br/>
sibling = -1 <--- values do not have siblings because key : value pairs are a 1 : 1 map <br/>

Visually, the token relationships can be conceptualized as a tree, with the below representation using token indices as nodes: <br/>
Note that an object with children only directs to its first child (if it exists). This is a consequency of using static allocation.
The mapping of object -> keys cannot be 1 -> many, because the parser would have no idea how many children a given object has at the 
outset. Instead, the mapping of object -> keys is of the form object -> first child -> second child -> ... Nth child. In this way,
an arbitrarily large number of child objects can be parsed without knowing the size of the actual tree beforehand.

```
[0]------------------------
    |  ^                  ^
    |  |                  |
    \  \                  \
    |   |                  |
    v   |                  |
    [ 1 ] -------------> [ 3 ]
      ^                    ^
      |                    |
       \                   \
        \                   \
       [ 2 ]               [ 4 ]
```

#### TOKEN SIZE ####

Tokens have a size property. The size property indicates how many tokens have the current token as their parent. 

**When a token has a non-zero size, the token immediately after it is its first child.**

EG: {"Token

#### TOKEN PARENT ####

Tokens have a parent property.

Tokens have a size parent relationship and a sibling relationship. 