***
 a.    Sub system name: INTAKE
 b.    Fabrication plan.
 c.    Interaction aspect details.
 d.    Program.
 e.    Built sub system image.
***
# _**INTAKE**_
***
# Building phase

## Fabrication plan
|Steps|Solutions|
|---|---|
|**Objectives**| To make rollers |
|**Materials**| Nylon rod / Acrylic sheet / PVC pipes |
|**Material chosen**| PVC pipes |
|**Reason**| Cheaper and easily available |

## Program

 `void setup() `
`{`
 `pinMode(30,OUTPUT);  `
 `pinMode(31,OUTPUT);`
 
`pinMode(8,INPUT);     `
  `Serial.begin(9600);`
`}`
 
`void loop()`
`{`
`digitalWrite(m1,HIGH);`
  `digitalWrite(m2,HIGH);`

  `if(digitalRead(ir)!=1)`
`{  delay(1000);`
  `digitalWrite(m1,HIGH);`
  `digitalWrite(m2,LOW);`
  `delay(500);`
  `digitalWrite(m1,HIGH); `
  `digitalWrite(m2,HIGH);`
  `delay(500);`
  `digitalWrite(m1,HIGH); `
  `digitalWrite(m2,LOW);`
  `delay(1000)`
`} `




         
