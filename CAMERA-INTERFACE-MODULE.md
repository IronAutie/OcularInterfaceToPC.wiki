
```
( COM 9020, INDEPENDENT STUDY PROJECT )
(           "FOR YOUR EYES ONLY"      )
( VILLANOVA UNIV. COMP. SCI. DEPT.    )
( SPRING SEMESTER 1985                )
(           FOR DR. RHODES            )
(           BY ANDREW FINE            )
(         - MICROSPEED SOURCE CODE    )
(           CAMERA INTERFACE MODULE   )

HEX                ( LITERALS BASE 16 )

( --- GLOSSARY OF FUNCTIONS ---       )

( DROPX      : DROP X BYTES OFF STACK!)
( ATCARD?    : BYTE AT LOC IN CARD?   )
( INCARD?    : PATTERN IN SOME CARD?  )
( WHATCARD?  : WHAT CARD HAS PATTERN? ) 
( SETPIA     : PRESET DS-65 CARD!     ) 
( DS65!      : AUTOLOCATE DS-65 CARD! )
( DOT?       : GET PIXEL!             )

( --- END OF GLOSSARY ---             )

( --- SYMBOL TABLE ---                )
0 CVARIABLE SLOT# 
0 CVARIABLE BYTE# 
0 CVARIABLE BYTE
0 CVARIABLE AND?
0 CVARIABLE HIBYTE
0 CVARIABLE OR?
0 CVARIABLE OFFSET
0 CVARIABLE DX
0 CVARIABLE DY
0 CVARIABLE PIXEL
( --- END OF SYMBOLS ---              )

( FOR THIS OPERAND :                  )
(    A PATTERN LENGTH [ FROM 1 ]      )
( DROP THAT MANY BYTES OFF STACK!     )
( [ STACK CLEANUP ROUTINE ]           )

: DROPX           ( FUNCTION NAME     )
  0               ( GET SIZE FR. STACK)
  DO              ( EACH BYTE DO :    )
   DROP           ( DROP TOP BYTE     )
  LOOP            ( NEXT BYTE         )
;

( FOR THESE OPERANDS :
(    A LITERAL BYTE  [ COMPARAND ]    )
(    A POSITION IN A CARD [ FROM 0 ]  )
(    WHICH CARD      [ SLOT NO. ]     )
( IS BYTE IN THAT PLACE IN THAT CARD? )
( [ 1 ON TOS IF TRUE, 0 OTHERWISE ]   )
```

