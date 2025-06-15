Présentation du LoRa : http://genelaix.free.fr/IMG/pdf/presentation_lora_lorawan.pdf

## Contraintes

- le taux d’utilisation ne doit pas excéder 1% => [source](https://airicom.com/blog/lorawan-un-reseau-basse-consommation-et-grande-portee-pour-les-objets-connectes/)
- ne peut pas recevoir et transmettre en même temps
- tout le monde reçoit s'il utilise la même fréquence

## Problème sur la carte Heltec V3

La bibliothèque est malheureusement incompatible avec le Heltec V3 à cause de son chipset SX1262.

Voir issue https://github.com/sandeepmistry/arduino-LoRa/issues/667

## Autres bibliothèques

### ropg/heltec_esp32_lora_v3

Version patchée.

Exemple : https://github.com/ropg/heltec_esp32_lora_v3/blob/main/examples/LoRa_rx_tx/LoRa_rx_tx.ino

Cette version ne compile pas, malgré l'application du correctif : https://github.com/ropg/heltec_esp32_lora_v3/issues/60#issuecomment-2430838276

### beegee-tokyo/SX126x-Arduino

https://github.com/beegee-tokyo/SX126x-Arduino/blob/master/examples/PingPong/PingPong.ino

Non testée.

### ✅ jgromes/RadioLib

Essayer avec RadioLib :  
https://github.com/jgromes/RadioLib/blob/master/examples/SX126x/SX126x_PingPong/SX126x_PingPong.ino

Malheureusement sans succès dans un premier temps.

Fonctionne après avoir utilisé la détection automatique du soc https://github.com/radiolib-org/RadioBoards