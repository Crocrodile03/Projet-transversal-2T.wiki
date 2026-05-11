## ****Partie ELEC****

Timothee
Dimitro


# ****Port d'un pico pi W****

<img width="272" height="407" alt="image" src="https://github.com/user-attachments/assets/226266d4-d2c8-4ade-a43d-8620aff6f243" />


# ****Objectif 1 : Clignoter une led sur pico pi W****

****Branchement**** : GPI00 --> LED --> RESSISTANCE --> GND

**Code**

     from machine import Pin
     import time

     # Utilise "LED" pour la LED intégrée ou 0 pour le GPIO 0
     led = Pin(0, Pin.OUT) 

     while True:
         led.toggle()    # Alterne l'état (allumé/éteint)
         time.sleep(0.5) # Attend 500ms


****Imahe teste****

<img width="368" height="491" alt="image" src="https://github.com/user-attachments/assets/9c24efb0-ee63-4c22-8da4-304f14270d12" />

