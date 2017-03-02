Given the MARC record:

    245  $aTitle / $cName
    500  $aA$aB$aC$xD
    650  $aAlpha
    650  $aBeta
    650  $aGamma

### Mapping simple fields
| Fix  | Result|
|------|-------|
| marc_map(245,title)            |  `title: "Title / Name"` |
| marc_map(245a,title)           |  `title: "Title / "`     |

**Append adds the result to a list**

|      |       |
|------|-------|
| marc_map(245,title.$append)    |  `title: [  "Title / Name" ] ` |
| marc_map(245a,title.$append)   |  `title: [  "Title / " ] ` |

**Split creates a list out of subfields**

|      |       |
|------|-------|
| marc_map(245,title, split:1)   |  `title: [  "Title / ", "Name" ] ` | 

**Nest for every field found**

|      |       |
|------|-------|
| marc_map(245, title, split:1, nested_arrays:1) | `title: [[  "Title / ", "Name" ]] ` | 


|      |       |
|------|-------|
| marc_map(500,note)             |  `note: "ABCD"` |
| marc_map(500a,note)            |  `note: "ABC"` |