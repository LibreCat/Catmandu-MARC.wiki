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
| marc_spec('245',title)            |  `title: "Title / Name"` |
| marc_spec('245$a',title)           |  `title: "Title / "`     |

**Append adds the result to a list**

|      |       |
|------|-------|
| marc_spec('245',title.$append)    |  `title: [  "Title / Name" ] ` |
| marc_spec('245$a',title.$append)   |  `title: [  "Title / " ] ` |

**Split creates a list out of subfields**

|      |       |
|------|-------|
| marc_spec('245',title, split:1)   |  `title: [  "Title / ", "Name" ] ` | 

**Nest creates a list for every field found**

|      |       |
|------|-------|
| marc_spec('245', title, split:1, nested_arrays:1) | `title: [[  "Title / ", "Name" ]] ` | 


**Field 500 has repeated subfields**

|      |       |
|------|-------|
| marc_spec('500',note)             |  `note: "ABCD"` |
| marc_spec('500$a',note)            |  `note: "ABC"` |
| marc_spec('500',note.$append)     |  `note: [ "ABCD" ]` |
| marc_spec('500$a',note.$append)    |  `note: [ "ABC" ]` |
| marc_spec('500',note, split:1)    |  `note: [ "A" , "B" , "C" , "D" ]` |
| marc_spec('500$a',note, split:1)   |  `note: [ "A" , "B" , "C" ]` |
| marc_spec('500$a',note, split:1, nested_arrays:1)   |  `note: [[ "A" , "B" , "C" ]]` |
| marc_spec('500$a',note.$append, split:1) | `note : [[ "A" , "B" , "C" ]]` |
| marc_spec('500$a',note.$append, split:1, nested_arrays: 1) | `note : [[[ "A" , "B" , "C" ]]]` |

**Field 650 has repeated fields**

|      |       |
|------|-------|
| marc_spec('650',subject)             |  `subject: "AlphaBetaGamma"` |
| marc_spec('650$a',subject)            |  `subject: "AlphaBetaGamma"` |
| marc_spec('650$a',subject.$append)    |  `subject: [ "Alpha", "Beta" , "Gamma" ] ` |
| marc_spec('650$a',subject, split:1)    |  `subject: [ "Alpha", "Beta" , "Gamma" ] ` |
| marc_spec('650$a',subject.$append, split:1)   |  `subject: [[ "Alpha" ,  "Beta" , "Gamma" ]] ` |
| marc_spec('650$a',subject, split:1, nested_arrays:1)    |  `subject: [["Alpha"], ["Beta"] , ["Gamma"]] ` |
| marc_spec('650$a',subject.$append, split:1, nested_arrays:1)    |  `subject: [[["Alpha"], ["Beta"] , ["Gamma"]]]` |

**Field 999 has repeated fields and subfields**

|      |       |
|------|-------|
| marc_spec('999',local)             |  `local: "XYZ"` |
| marc_spec('999$a',local)            |  `local: "XYZ"` |
| marc_spec('999$a',local.$append)    |  `local: [ "XY", "Z" ]` |
| marc_spec('999$a',local, split:1)   |  `local: [ "X" , "Y", "Z" ]` |
| marc_spec('999$a',local.$append, split:1)   |  `local: [[ "X" , "Y", "Z" ]]` |
| marc_spec('999$a',local, split:1, nested_arrays:1) | `local: [ ["X" , "Y"] , ["Z"] ]` |
| marc_spec('999$a',local.$append, split:1, nested_arrays:1) | `local: [[ ["X" , "Y"] , ["Z"] ]]` |

**The dot (.) is a wildcard**

(...) means take any field

|      |       |
|------|-------|
| marc_spec('...',all)             |  `all: "Title / NameABCDAlphaBetaGammaXYZ"` |
| marc_spec('...$a',all)            |  `all: "Title / ABCAlphaBetaGammaXYZ"` |
| marc_spec('...$a',all.$append)    |  `all: [ "Title / ABCAlphaBetaGammaXYZ" ]` |
| marc_spec('...$a',all, split:1)   |  `all: [ "Title / " , "A" , "B" , "C", "Alpha" , "Beta" , "Gamma" , "X" , "Y", "Z" ]` |
| marc_spec('...$a',all, split:1, nested_arrays:1)   |  `all: [ ["Title / "] , ["A" , "B" , "C"], ["Alpha"] , ["Beta"] , ["Gamma"] , ["X" , "Y"], ["Z"] ]` |