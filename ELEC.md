## ****Partie ELEC****

Timothee

Dimitro


# ****PIN d'un pico pi W (Rappel)****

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


****Image teste****

<img width="368" height="491" alt="image" src="https://github.com/user-attachments/assets/9c24efb0-ee63-4c22-8da4-304f14270d12" />










# ****Objectif 2 : Clignoter une led en fonction du bouton sur pico pi W****

****Branchement**** : GP14 --> Buton -->  GND

**Code**

     from machine import Pin
     import time

     # Configuration de la LED sur GP0
     led = Pin(0, Pin.OUT)

     button = Pin(14, Pin.IN)

     print("Programme prêt !")

     while True:
         # Vérifie si le bouton est pressé (valeur == 1)
         if button.value() == 1:
             print("Bouton appuyé !")
             led.value(0) # Allume la LED quand on appuie
             time.sleep(0.2) # Petit délai pour éviter les rebonds
         else:
             led.value(1) # Éteint la LED sinon
    
**Image**

<img width="286" height="287" alt="image" src="https://github.com/user-attachments/assets/25cdb3b3-1e56-4354-9e4d-4a6a387b0dcb" />









# ****Objectif 3 : Clignoter une led en focntion du bouton et afficher les resultat sur un site sur le pico pi en Wifi****

****Ajout login WIFI (Partage de co)**** : 



