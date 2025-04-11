# Fonctionnalités du firmware

Système de traductions

Interface web de configuration

- réseau (configuration d'accès à un AP local)
- capteurs (quels capteurs sont disponibles)
- api (cibles vers lequel envoyer les données)

![image](https://github.com/user-attachments/assets/4d243aaa-cae6-4138-8dba-51718a2d0023)

# API

Documentation : https://api.sensor.community/v1/push-sensor-data

Exemple brut :

```http
POST /v1/push-sensor-data/ HTTP/1.1
Host: api.sensor.community
X-Sensor: esp32-1234
X-Pin: 1
Content-Type: application/json
Content-Length: 219

{
    "sensordatavalues": [
        {
            "value_type": "temperature",
            "value": "yo mon pote"
        },
        {
            "value_type": "noise_LAeq",
            "value": "hey"
        }
    ]
}
```