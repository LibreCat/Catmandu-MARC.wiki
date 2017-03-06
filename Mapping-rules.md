Given the MARC record:

    245  $aTitle / $cName
    500  $aA$aB$aC$xD
    650  $aAlpha
    650  $aBeta
    650  $aGamma
    999  $aX$aY
    999  $aZ

| Fix  | Result|
|------|-------|
| marc_map(245,title)            |  `title: "Title / Name"` |
| marc_map(245a,title)           |  `title: "Title / "`     |
| marc_map(245$a,title)          |  `title: "Title / "`     |
| marc_map(245ac,title)          |  `title: "Title / Name"` |
| marc_map(245$a$c,title)          |  `title: "Title / Name"` |
| marc_map(245ca,title)          |  `title: "Title / Name"` |
| marc_map(245ca,title,pluck:1)  |  `title: "NameTitle / "` |
| marc_map(245ca,title,pluck:1,join:" ")  |  `title: "Name Title / "` |

**Append adds the result to a list**

|      |       |
|------|-------|
| marc_map(245,title.$append)    |  `title: [  "Title / Name" ] ` |
| marc_map(245a,title.$append)   |  `title: [  "Title / " ] ` |

**Split creates a list out of subfields**

|      |       |
|------|-------|
| marc_map(245,title, split:1)   |  `title: [  "Title / ", "Name" ] ` | 

**Nest creates a list for every field found**

|      |       |
|------|-------|
| marc_map(245, title, split:1, nested_arrays:1) | `title: [[  "Title / ", "Name" ]] ` | 


**Field 500 has repeated subfields**

|      |       |
|------|-------|
| marc_map(500,note)             |  `note: "ABCD"` |
| marc_map(500a,note)            |  `note: "ABC"` |
| marc_map(500,note.$append)     |  `note: [ "ABCD" ]` |
| marc_map(500a,note.$append)    |  `note: [ "ABC" ]` |
| marc_map(500,note, split:1)    |  `note: [ "A" , "B" , "C" , "D" ]` |
| marc_map(500a,note, split:1)   |  `note: [ "A" , "B" , "C" ]` |
| marc_map(500a,note, split:1, nested_arrays:1)   |  `note: [[ "A" , "B" , "C" ]]` |
| marc_map(500a,note.$append, split:1) | `note : [[ "A" , "B" , "C" ]]` |
| marc_map(500a,note.$append, split:1, nested_arrays: 1) | `note : [[[ "A" , "B" , "C" ]]]` |

**Field 650 has repeated fields**

|      |       |
|------|-------|
| marc_map(650,subject)             |  `subject: "AlphaBetaGamma"` |
| marc_map(650a,subject)            |  `subject: "AlphaBetaGamma"` |
| marc_map(650a,subject.$append)    |  `subject: [ "Alpha", "Beta" , "Gamma" ] ` |
| marc_map(650a,subject, split:1)    |  `subject: [ "Alpha", "Beta" , "Gamma" ] ` |
| marc_map(650a,subject.$append, split:1)   |  `subject: [[ "Alpha" ,  "Beta" , "Gamma" ]] ` |
| marc_map(650a,subject, split:1, nested_arrays:1)    |  `subject: [["Alpha"], ["Beta"] , ["Gamma"]] ` |
| marc_map(650a,subject.$append, split:1, nested_arrays:1)    |  `subject: [[["Alpha"], ["Beta"] , ["Gamma"]]]` |

**Field 999 has repeated fields and subfields**

|      |       |
|------|-------|
| marc_map(999,local)             |  `local: "XYZ"` |
| marc_map(999a,local)            |  `local: "XYZ"` |
| marc_map(999a,local.$append)    |  `local: [ "XY", "Z" ]` |
| marc_map(999a,local, split:1)   |  `local: [ "X" , "Y", "Z" ]` |
| marc_map(999a,local.$append, split:1)   |  `local: [[ "X" , "Y", "Z" ]]` |
| marc_map(999a,local, split:1, nested_arrays:1) | `local: [ ["X" , "Y"] , ["Z"] ]` |
| marc_map(999a,local.$append, split:1, nested_arrays:1) | `local: [[ ["X" , "Y"] , ["Z"] ]]` |

**The dot (.) is a wildcard**

(...) means take any field

|      |       |
|------|-------|
| marc_map(...,all)             |  `all: "Title / NameABCDAlphaBetaGammaXYZ"` |
| marc_map(...a,all)            |  `all: "Title / ABCAlphaBetaGammaXYZ"` |
| marc_map(...a,all.$append)    |  `all: [ "Title / ABCAlphaBetaGammaXYZ" ]` |
| marc_map(...a,all, split:1)   |  `all: [ "Title / " , "A" , "B" , "C", "Alpha" , "Beta" , "Gamma" , "X" , "Y", "Z" ]` |
| marc_map(...a,all, split:1, nested_arrays:1)   |  `all: [ ["Title / "] , ["A" , "B" , "C"], ["Alpha"] , ["Beta"] , ["Gamma"] , ["X" , "Y"], ["Z"] ]` |