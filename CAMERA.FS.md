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

: ATCARD?         ( FUNCTION NAME     )
  SLOT# C!        ( GET VARS FROM STK )
  BYTE# C!
  BYTE  C!
   SLOT# C@       ( SLOT TO ADDR BLK  )
   100 *
   C000 +         ( BASE CARD IO ADDR )
   BYTE# C@ +     ( ADD BYTE OFFSET   )
   C@             ( BYTE FR. CARD     )
  BYTE C@         ( GET BYTE QUERY    )
  =               ( COMPARE BYTES     )
;

( FOR THESE OPERANDS :                )
(    A BYTE PATTERN IN REVERSE ORDER  )
(    PATTERN SIZE [ FROM 1 ]          )
( IS BYTE PATTERN IN PRESENT SLOT#?   )
( [ 1 ON TOS IF TRUE, 0 OTHERWISE ]   )

: INCARD?         ( FUNCTION NAME     )
  1 AND? C!       ( PRESENT "AND" FLAG)
  HIBYTE C@ 1 +
  1
  DO              ( EACH BYTE DO :    )
   I PICK         ( GET THE BYTE      )
   I 1 -          ( WHERE ON CARD?    )
   SLOT# C@       ( WHICH CARD?       )
   ATCARD?        ( IS BYTE THERE?    )
   IF             ( YES : DO NOTHING  )
   ELSE           ( NO  :             )
    0 AND? C!     (  MAKE "AND" FALSE )
    LEAVE         (  LEAVE LOOP       )
   THEN
  LOOP            ( NEXT BYTE         )
  AND? C@
;

( FOR THESE OPERANDS :                )
(    A BYTE PATTERN IN REVERSE ORDER  )
(    PATTERN SIZE [ FROM 1 ]          )
( WHAT CARD HAS THE PATTERN?          )
( [ SOME SLOT NUMBER, ELSE 255 ]      )

: WHATCARD?       ( FUNCTION NAME     )
  FF OR? C!       ( SET "OR" FLAG     )
  HIBYTE C!       ( GET SIZE          )
  7 1 +           ( SLOTS 7           )
  0               (  THRU 0           )
  DO              ( EACH SLOT DO :    )
    I SLOT# C!    ( FOR SOME CARD     )
    INCARD?       ( PATTERN IN CARD?  )
    IF            ( YES :             )
     I OR? C!     (  GET CARD'S SLOT  )
     LEAVE        (  LEAVE LOOP       )
    THEN          ( NO : DO NOTHING   )
  LOOP	          ( NEXT CARD	      )
  HIBYTE G? DROPX ( ERASE PATTERN     )
  OR? G@	  ( SHOW ANSWER	      ) 
;

( NO OPERANDS :                       )
( PRESET THE DS65 DIGITIZER CARD.     ) 
( USE THE OFFSET CALCULATED IN THE    )
( FUNCTION BELOW.	              )

: SETPIA	  ( FUNCTION NAME     )
  0
  OFFSET G@
  C001 + C!	  ( INIT PIA A TO 0   ) 
  0
  OFFSET C@
  C003 + C!	  ( INIT PIA B TO 0   ) 
  FF
  OFFSET C@
  C000 + C!	  ( INIT X DIR TO FF  ) 
  FF
  OFFSET C@
  C002 + C!	  ( INIT Y DIR TO FF  ) 
  34
  OFFSET C@
  C001 + C!	  ( CNTRL LINE 2 LOW  ) 
  2C
  OFFSET G@
  C003 + G!	  ( AUTOSTROBE LINE 2 ) 
;

( NO OPERANDS :	                      )
( PREPARE THE DS65 DIGITIZER CARD.    )
( IF CARD NOT PRESENT, HALT!	      ) 

: DS65! 	  ( FUNCTION NAME     )
  8A 2A 85	  ( LEAD BYTES ON CARD)
  3	          ( SIZE OF PATTERN   )
  WHATCARD?	  ( WHAT CARD IS DS65?)
  DUP	          ( COPY ANSWER       )
  FF =	          ( CARD NOT IN APPLE?)
  IF 	          ( YES :	      )
   HOME	          ( CURSOR HOME	      )
   " PLEASE INSERT THE DS65 DIGITIZER
     CARD IN ANY AVAILABLE SLOT "
   S.	          ( SHOW ERROR MESS.  )
   CR	          ( CARRIAGE RETURN   )
   FF3A CALL	  ( AUDIBLE ALARM     )
   BASIC	  ( BOUNCE OUT,HALT!  )
  ELSE	          ( NO:	              )
   10 *	          ( MAP SLOT TO PAGE  )
   80 +	          ( COMPUTE OFFSET    )
   OFFSET C!	  ( STORE OFFSET      )
   SETPIA	  ( PRESET DS65'S PIA ) 
  THEN
;

( NO OPERANDS :	                      )
( ASSEMBLY LANGUAGE ROUTINE TO        )
( DIGITIZE A POINT. POINT LOCATION IS )
( STORED AT DX, DY. BRIGHTNESS STORED )
( AT LOCATION PIXEL.                  )	
		
LABEL	   DOT?	  ( FUNCTION NAME     )
 OFFSET	   LDA,	  ( INDEX REG. :=     )
           TAY,	  ( CARD LOC. OFFSET  )
 DX	   LDA,	  ( X DIR. := COORD.  )
 C000  ,Y  STA,	
 DY	   LDA,	
 C002  ,X  STA,   ( Y DIR. := COORD.  )
		
 BEGIN,		  ( LOOP:             )
  C001 ,Y  LDA,	  ( SEE PIA A FLAGS   )
 ENDPL,		  ( UNTIL HI BIT LOW! )
		
 3F #	   LDA,	
 C000  ,Y  STA,	  ( TURN OFF OUTPUTS  )
 CO00  ,X  LDA,	  ( LOC. PIXEL :=     )
 PIXEL	   STA,	  ( BRIGHTNESS FOUND  )
           RTS,	
NEXT		
		
DEC		  ( RESET TO BASE 10  )
```

