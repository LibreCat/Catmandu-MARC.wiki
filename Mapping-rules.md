Given the MARC record:

    245  $aTitle / $cName
    500  $aA$aB$aC
    650  $aAlpha
    650  $aBeta
    650  $aGamma

| Fix  | Result|
|------|-------|
| marc_map(245,title)            |  `title: "Title / Name"` |
| marc_map(245a,title)           |  `title: "Title / "`     |
| marc_map(245,title.$append)    |  `title: [  "Title / Name" ] ` |
| marc_map(245a,title.$append)   |  `title: [  "Title / " ] ` |