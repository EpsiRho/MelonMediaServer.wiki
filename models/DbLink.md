# DbLink

The `DbLink` class is a simple reference to another object in the database, containing its `_id` and `Name`.

## Properties

|Property|Type|Description|
|---|---|---|
|`_id`|`string`|The unique identifier of the referenced object.|
|`Name`|`string`|The name of the referenced object.|

## Constructors

- `DbLink()`: Initializes a new instance of the `DbLink` class.
- `DbLink(Track t)`: Creates a `DbLink` from a `Track` object.
- `DbLink(Album a)`: Creates a `DbLink` from an `Album` object.
- `DbLink(Artist a)`: Creates a `DbLink` from an `Artist` object.