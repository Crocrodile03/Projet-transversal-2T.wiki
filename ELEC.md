## **Partie ELEC**

Timothee

Dmytro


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

**On ne branche rien en plus, on ajoute le wifi du pico pi**

ATTENTION DU FAIT DE LA PUISSANCE FAIBLE DU PROCESEUR LA LED PEUT CLIGNITER DE MANI2RE ALEATOIRE SI ON APPUI PENDNAT QUE LE PICO PI ENVOI LES DONNEES EN WIFI

**Code**

     import network
     import socket
     import time
     from machine import Pin

     # --- Config Wi-Fi ---
     SSID = "0001"
     PASSWORD = "00000001"

     # On garde tes paramètres exacts
     led = Pin(0, Pin.OUT)
     button = Pin(14, Pin.IN)

     # 1. Connexion au Wi-Fi
     wlan = network.WLAN(network.STA_IF)
     wlan.active(True)
     wlan.connect(SSID, PASSWORD)

     print("Connexion au Wi-Fi...")
     while not wlan.isconnected():
         time.sleep(0.5)

     ip = wlan.ifconfig()[0]
     print(f"Connecté ! Adresse IP : http://{ip}")

     # 2. Setup du serveur
     s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
     s.bind(('', 80))
     s.listen(5)
     s.settimeout(0.1) # Permet de ne pas bloquer ta boucle "while True"

     print("Programme prêt !")

     while True:
         # --- TON CODE EXACT (ZERO PB) ---
        if button.value() == 1:
             # print("Bouton appuyé !") # Optionnel : peut ralentir un peu le web
             led.value(0) 
             etat_bouton = "APPUYE"
         else:
             led.value(1) 
             etat_bouton = "RELACHE"

         # --- PARTIE RESEAU (S'adapte à ton code) ---
         try:
             try:
                 client, addr = s.accept()
             except OSError:
                 continue # Personne ne se connecte, on retourne direct au bouton

             request = client.recv(1024)
        
             # Envoi de la page avec rafraîchissement auto toutes les 2 secondes
             html = "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n"
             html += "<html><head><meta http-equiv='refresh' content='2'></head>"
             html += f"<body><h1>Etat du bouton : {etat_bouton}</h1>"
             html += "<p>La page s'actualise toute seule.</p></body></html>"
        
             client.send(html)
             client.close()
         except:
             if 'client' in locals():
                 client.close()







# ****Objectif 4 : Test d'un capteur a ultrasson HC04****

****Branchement**** : 

Vcc pin 36 

Gnd pin 3

Trig gp15

Echo gp14

**Objectif afficher la distace dans la consol de thony**

<img width="497" height="96" alt="image" src="https://github.com/user-attachments/assets/b0102bb2-dc35-4279-ac9c-4e35ea3d4ae4" />


**Code**

     import machine
     import utime

     # Configuration des broches
     trig = machine.Pin(15, machine.Pin.OUT)
     echo = machine.Pin(14, machine.Pin.IN)

     def get_distance():
         # 1. On s'assure que le Trig est bas
         trig.low()
         utime.sleep_us(2)
    
         # 2. On envoie une impulsion de 10 microsecondes
         trig.high()
         utime.sleep_us(10)
         trig.low()
    
         # 3. On attend que l'Echo passe à l'état haut (début du signal)
         while echo.value() == 0:
             signaloff = utime.ticks_us()
        
         # 4. On attend que l'Echo repasse à l'état bas (fin du signal)
         while echo.value() == 1:
             signalon = utime.ticks_us()
    
         # 5. Calcul de la durée du trajet
         timepassed = signalon - signaloff
    
         # 6. Calcul de la distance (vitesse du son : 343 m/s ou 0.0343 cm/us)
         # On divise par 2 car le son fait l'aller-retour
         distance = (timepassed * 0.0343) / 2
    
         return distance

     # Boucle principale
     while True:
         dist = get_distance()
         print("Distance : {:.2f} cm".format(dist))
         utime.sleep(1)

<img width="423" height="436" alt="image" src="https://github.com/user-attachments/assets/78364b6f-b9c0-404b-bf93-6ce06f58d883" />











# ****Objectif 5 : Test d'un capteur distance Sharp GP2Y0A21YK0F****

****Branchement**** : 

Vcc pin VBUS

GND pin 3

DATA pin GPIO26


**Code**


     import machine
     import time

     # Initialize ADC on Pin 26
     adc = machine.ADC(26)

     def get_distance():
         # Read raw 16-bit value (0-65535)
         raw_value = adc.read_u16()
    
         # Convert to voltage (Pico uses 3.3V reference)
         voltage = raw_value * (3.3 / 65535)
    
         # Prevent division by zero if voltage is too low
         if voltage < 0.4:
             return "Out of range (Too far)"
    
         # Standard formula for GP2Y0A21: Distance(cm) = 27.86 / (voltage - 0.42)
         # Note: These sensors are non-linear, so results are approximate.
         distance_cm = 27.86 / (voltage - 0.1) 
    
         return round(distance_cm, 2)

     print("Starting Distance Sensor...")

     while True:
         dist = get_distance()
         if isinstance(dist, float):
             print(f"Distance: {dist} cm")
         else:
             print(dist)
    
         time.sleep(0.5)

<img width="363" height="512" alt="image" src="https://github.com/user-attachments/assets/5aab7ec5-c887-4900-a0e4-cbc05385e3e2" />













# ****Objectif 6 : Choix du capteur de distance****

Nous avons choisit le capteur de distance HC04 a ultrasson, car c'est un capteur numerique qui est plus fiable que le capteur Sharp GP2Y0A21YK0F, qui est lui analogique et mesure moins loin.

Le bouton n'etait pas suffisament stable, nous avons utilisé un resistance de pull-up - le bouton est devenu tres fiable ; nous avons fait le choix de connecter le bouton d'un gpio vers un gpio.











# ****Objectif 7 : Ajourt du MQTT****

**Utilite**

MQTT est utile parce qu’il permet une communication légère, rapide et fiable. MQTT est idéal pour envoyer des données de capteurs ou recevoir des commandes, même sur un réseau limité.

Le Raspberry Pi Pico W envoie les données (bouton, distance) via le Wi‑Fi vers l’ordinateur. Celui‑ci utilise MQTT pour recevoir, organiser et traiter ces informations en temps réel.


**Branchements**

La sonde ultra-sons est bronchee sur GPIO 14 & 15, VCC 3,3V et GND; la boutton est bronchee sur GPIO 1 et utilise GPIO 2 comme un VCC avec un resistance de pull-down. 

**code**
```python
import network
import time
from machine import Pin, time_pulse_us
from umqtt.simple import MQTTClient

# --- CONFIG ---
MQTT_BROKER = "10.66.116.44" 
CLIENT_ID = "Pico_Timothee"

led = Pin(0, Pin.OUT)
button = Pin(1, Pin.IN, Pin.PULL_UP)
trig = Pin(14, Pin.OUT)
echo = Pin(15, Pin.IN)

# --- CONNEXION WIFI ---
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect("0001", "00000001")

print("Attente WiFi...")
while not wlan.isconnected(): 
    time.sleep(0.5)
print("WiFi Connecté !")

# --- CONNEXION MQTT ---
# On met un keepalive pour eviter les deconnexions intempestives
client = MQTTClient(CLIENT_ID, MQTT_BROKER, keepalive=60)

def reconnect():
    print("Echec connexion MQTT, tentative de reconnexion...")
    time.sleep(5)
    try:
        client.connect()
    except:
        pass

try:
    client.connect()
    print("Connecté au Broker MQTT !")
except:
    reconnect()

def get_distance():
    trig.low()
    time.sleep_us(2)
    trig.high()
    time.sleep_us(10)
    trig.low()
    duree = time_pulse_us(echo, 1, 30000)
    return round((duree * 0.0343) / 2, 1) if duree > 0 else 0

print("Envoi des donnees vers Mosquitto...")

while True:
    # Logique bouton (Ta base stable)
    valeur_bouton = button.value()
    led.value(0 if valeur_bouton == 0 else 1)
    
    # Lecture distance
    dist = get_distance()
    
    # Envoi au PC
    try:
        # On publie les messages
        client.publish("pico/distance", str(dist))
        client.publish("pico/bouton", "APPUYE" if valeur_bouton == 0 else "RELACHE")
    except Exception as e:
        # Si ca plante (ex: micro-coupure WiFi), on essaie de reconnecter proprement
        print("Erreur d'envoi, reconnexion en cours...")
        try:
            
            print("Ping vers le PC...")
            import os
# Remplace par l'IP de ton PC actuelle
            os.system("ping -c 1 10.66.116.44")
            client.connect()
        except:
            pass
            
    time.sleep(0.5)
```


<img width="622" height="356" alt="image" src="https://github.com/user-attachments/assets/d1215d5d-093f-42b7-bd60-5fa4b06f7073" />

# ****Objectif 8 : Logique appropriée du bouton****

**Nouvelle logique**

Le bouton fonctionne comme un tumbler d'état - chaque clic change l'état (ON -> OF -> ON, etc.).

**Changement mineur de HTML**

Ce changement permet de rafraîchir la page moins violemment - la page est plus rapide et plus stable.

**Code**

```python
import network
import socket
import time
from machine import Pin, time_pulse_us

# --- CONFIGURATION ---
SSID = "Linksys08470"
PASSWORD = "scqx3iiphv"

led = Pin(0, Pin.OUT)
button = Pin(1, Pin.IN, Pin.PULL_UP)
etat_boutton=1

# Capteur de distance HC-SR04
trig = Pin(14, Pin.OUT)
echo = Pin(15, Pin.IN)

def get_distance():
    trig.low()
    time.sleep_us(2)
    trig.high()
    time.sleep_us(10)
    trig.low()
    
    duree = time_pulse_us(echo, 1, 30000)
    if duree < 0:
        return 0
    distance = (duree * 0.0343) / 2
    return round(distance, 1)

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(SSID, PASSWORD)

while not wlan.isconnected():
    time.sleep(0.5)

ip = wlan.ifconfig()[0]
print(f"Connecté ! http://{ip}")

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('', 80))
s.listen(5)
s.settimeout(0.1)

while True:
    # Logique Bouton & LED
    valeur_bouton = button.value()
    if valeur_bouton == 0:
        etat_boutton*=-1
    if etat_boutton==1:
        led.value(1)
        etat = "ON"
    else:
        led.value(0)
        etat = "OFF" 

    # Lecture Distance
    dist = get_distance()

    try:
        try:
            client, addr = s.accept()
        except OSError:
            continue

        request = client.recv(1024)
        
        response = "HTTP/1.1 200 OK\r\n"
        response += "Content-Type: text/html\r\n"
        response += "Cache-Control: no-cache\r\n"
        response += "Connection: close\r\n\r\n"
        
        html = f"""
        <html>
            <head>
                <script>
                setInterval(() => {{
                    fetch("/")
                        .then(r => r.text())
                        .then(html => {{
                            const doc = new DOMParser().parseFromString(html, "text/html");
                            document.getElementById("etat").innerHTML =
                                doc.getElementById("etat").innerHTML;
                            document.getElementById("dist").innerHTML =
                                doc.getElementById("dist").innerHTML;
                        }});
                }}, 1000);
                </script>
            </head>

            <body style='font-family: Arial; text-align: center;'>
                <h1>Tableau de bord Pico W</h1>

                <p style='font-size: 20px;'>
                    Bouton : <strong id="etat">{etat}</strong>
                </p>

                <div style='background: #f0f0f0; padding: 20px; border-radius: 10px; display: inline-block;'>
                    <h2>Distance mesuree</h2>
                    <p style='font-size: 40px; color: blue;' id="dist">{dist} cm</p>
                </div>
            </body>
        </html>
        """
        
        client.send(response + html)
        client.close()
    except:
        if 'client' in locals(): 
            client.close()
```
