

# Search

Search for documents

`async game.module.get('tagit').api.search(searchString, options) -> Promise.<Array.<object>>`

## Parameters

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| searchString | String | | A tokenized search string |
| options | Object | `{limit:20}` | Options to modify the search |

## Returns

An array of results.

```
[{
  id:String,
  type:String,
  name:String,
  img:String,
  tags:[Object],
  document:Object?,
  pack:String?
}]
```

## Search String

---

The search string is composed of multiple tokenized search items separated by merge tokens.  Unquoted white space defaults to `&&` merge.

A string is composed of `Filter Token`s and `Merge Token`s in alternating terms.  Filter results on the left, filter results on the right, then find their intersection or union.

## Filter Tokens

Filter tokens perform searches within foundry, filtering the results to the desired output.

### Tag Token

---

- `tagToken`
- `"tagToken with whitespace"`
- `tag:tagToken`
- `tag:"tagToken with whitespace"`

Search for documents with that contains `tagToken`.

**Examples**

| Example               | Results                                    |
|:----------------------|:-------------------------------------------|
| `fire`                | List of documents with `fire` tag          |
| `"house of fire"`     | List of documents with `house of fire` tag |
| `tag:fire`            | List of documents with `fire` tag          |
| `tag:"house of fire"` | List of documents with `house of fire` tag |

### Tag Token with value

---

- `tagToken[operator]value`

Search for documents with `tagToken` and a `value` that evaluates to try by `operator`.

| Operator | Result                                                                                 |
|:---------|:---------------------------------------------------------------------------------------|
| `:`, `=` | List of documents with `tagToken` and a value that equals `value`                      |
| `>`      | List of documents with `tagToken` and a value that is greater than `value`             |
| `>=`     | List of documents with `tagToken` and a value that is greater than or equal to `value` |
| `<`      | List of documents with `tagToken` and a value that is less than `value`                |
| `<=`     | List of documents with `tagToken` and a value that is less than or equal to `value`    |

**Examples**

| Example            | Results                                                                                |
|:-------------------|:---------------------------------------------------------------------------------------|
| `level:1`          | List of documents with `tagToken` of `level` and a value equal to `1`                  |
| `level>=13`        | List of documents with `tagToken` of `level` and a value greater than or equal to `13` |
| `spell<9`          | List of documents with `tagToken` of `spell` and a value less than `9`                 |
| `"age of ashes":5` | List of documents with `tagToken` of `age of ashes` and a value equal to `5`           |

### Name Token

---

- `(name|n):nameToken`
- `(name|n):"nameToken with whitespace"`

Search for documents that contains name `nameToken`.  Search is case insensitive.

**Examples**

| Example                   | Results                                                   |
|:--------------------------|:----------------------------------------------------------|
| `name:army`               | List of documents that has `army` in the name             |
| `name:"army of darkness"` | List of documents that has `army of darkness` in the name |
| `n:army`                  | List of documents that has `army` in the name             |
| `n:"army of darkness"`    | List of documents that has `army of darkness` in the name |

### Type Token

---

- `(document-type|type|t):documentTypeToken`
- `(document-type|type|t):documentTypeToken`

Search for documents with a type of `documentTypeToken`.  Search is case insensitive.

| Document Type Token            | Result                                   |
|:-------------------------------|:-----------------------------------------|
| `JournalEntry`, `journal`, `j` | Returns documents of type `JournalEntry` |
| `Scene`, `s`                   | Returns documents of type `Scene`        |
| `Actor`, `a`                   | Returns documents of type `Actor`        |
| `Item`, `i`                    | Returns documents of type `Item`         |
| `Token`, `t`                   | Returns documents of type `Token`        |

**Examples**

| Example                      | Results                                           |
|:-----------------------------|:--------------------------------------------------|
| `document-type:JournalEntry` | List of documents that are of type `JournalEntry` |
| `type:journal`               | List of documents that are of type `JournalEntry` |
| `t:j`                        | List of documents that are of type `JournalEntry` |

## Merge Tokens

---

Take the union or intersection of two filter tokens

| Token                  | Operation    | Logical |
|:-----------------------|:-------------|:--------|
| `&&`, `<whitespace>`   | Intersection | AND     |
| `\|\|`                 | Union        | OR      |

**Examples**

| Example                   | Results                                                        |
|:--------------------------|:---------------------------------------------------------------|
| `fire && elemental`       | List of documents with both `fire` and `elemental` tags        |
| `fire elemental`          | List of documents with both `fire` and `elemental` tags        |
| `fire "army of darkness"` | List of documents with both `fire` and `army of darkness` tags |
| `fire \|\| air`             | List of documents with either `fire` or `air` tags             |

## Groups

---

Groups complete their evaluation before merging with another token or group.  Can be nested.

- `(filterToken mergeToken filterToken)`

| Example                                 | Results                                                                                                  |
|:----------------------------------------|:---------------------------------------------------------------------------------------------------------|
| `(t:j \|\| t:a) && fire`                | List of `JournalEntry`s or `Actor`s with tag `fire`                                                      |
| `(fire elemental) \|\| dragon`          | List of documents with both `fire` and `elemental` tags.  Also includes documents with the `dragon` tag. |
| `((fire elemental) \|\| dragon) && t:a` | List of `Actor`s with both `fire` and `elemental` tags.  Also includes `Actor`s with the `dragon` tag.   |