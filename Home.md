# PoC ESP-NOW (Tarea #998)

**Integrantes:** Zaragoza Bahena S. Alexia e Itzá Hernández Jael Asaf
**Hardware:** ESP32-S3-N16R8 (una por integrante)
**Entorno:** Visual Studio Code + PlatformIO (Mac y Windows)
**Código:** https://github.com/[lexzaraa]/espnow-pocs

## Direcciones MAC
| Integrante | Equipo | MAC |
|---|---|---|
| Zaragoza aLexia | Mac | 7C:4F:AD:B7:71:18 |
| Hernández Asaf | Windows | 68:EE:8F:4C:45:F0 |

## Práctica 1: Comunicación unidireccional
**Objetivo:** enviar mensajes de una placa (emisor) a otra (receptor) usando su MAC.
**Roles:** Mac = emisor, Windows = receptor.

**Cómo funciona:** el emisor registra la MAC del receptor y envía una estructura con un texto y un contador cada 2 segundos. El receptor registra un callback que imprime lo que llega. El emisor recibe un ACK del receptor y por eso reporta "Entregado".

**Problemas encontrados y solución:**
- `WiFi.macAddress()` devolvía 00:00:00:00:00:00 → se leyó la MAC con `esp_read_mac()`.
- El puerto serial estaba ocupado al subir el código → se cerró el monitor serial.
- "Falló la entrega" → se verificó la MAC del receptor y se fijó el canal WiFi en 1 en ambas placas.

**Resultado:** 



## Práctica 2: Comunicación con broadcast
**Objetivo:** enviar un mensaje a todas las placas en el alcance usando FF:FF:FF:FF:FF:FF.
**Diferencia clave:** en broadcast no hay ACK; "Enviado" no garantiza recepción.
**Resultado:** [captura o video]

## Práctica 3: Comunicación bidireccional
_(pendiente)_

## Práctica 4: Comunicación con encripción
_(pendiente)_

## Distancia máxima
_(se mide en clase)_