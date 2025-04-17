# Fonctionnalités du firmware

Système de traductions

Interface web de configuration

- réseau (configuration d'accès à un AP local)
- capteurs (quels capteurs sont disponibles)
- api (cibles vers lequel envoyer les données)

![image](https://github.com/user-attachments/assets/4d243aaa-cae6-4138-8dba-51718a2d0023)

# API

## Accès

1. Se créer un compte : https://devices.sensor.community

2. Se créer un capteur : https://devices.sensor.community/sensors

![image](https://github.com/user-attachments/assets/7488d3d2-c571-4052-9738-e7b09eb0f4aa)

Les paramètres les plus importants sont mis en évidence.

3. Faire les appels (voir [Utilisation](#Utilisation))

## Utilisation

Documentation : https://api.sensor.community/v1/push-sensor-data

Exemple brut :

```http
POST /v1/push-sensor-data/ HTTP/1.1
Host: api.sensor.community
X-Sensor: esp32-123456
X-Pin: 7
Content-Type: application/json
Content-Length: 219

{
    "sensordatavalues": [
        {
            "value_type": "temperature",
            "value": "10"
        },
        {
            "value_type": "noise_LAeq",
            "value": "30"
        }
    ]
}
```

Les résultats sont disponibles après quelques secondes d'attente :

![image](https://github.com/user-attachments/assets/126b88c0-f8d4-4201-8652-f7c23a8ba3ff)

Authentifications actuelles :

esp32-1234
- Pin 7
- Pin 10 (BMP280)
