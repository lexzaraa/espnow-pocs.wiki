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

**Código usando en src/main.cpp:** 

#include <Arduino.h>
#include <WiFi.h>
#include <esp_wifi.h>
#include <esp_now.h>
#include <esp_mac.h>

// MAC del RECEPTOR (la placa de tu amigo, Windows)
uint8_t receiverMac[] = {0x68, 0xEE, 0x8F, 0x4C, 0x45, 0xF0};

typedef struct struct_message {
  char text[32];
  uint32_t counter;
} struct_message;

struct_message outgoing;
uint32_t counter = 0;

#if ESP_ARDUINO_VERSION >= ESP_ARDUINO_VERSION_VAL(3, 3, 0)
void onSent(const wifi_tx_info_t *info, esp_now_send_status_t status) {
#else
void onSent(const uint8_t *mac, esp_now_send_status_t status) {
#endif
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "  -> Entregado" : "  -> Falló la entrega");
}

void setup() {
  Serial.begin(115200);
  delay(3000);

  WiFi.mode(WIFI_STA);
  delay(100);

  // Fijar canal 1 (debe ser el mismo en el receptor)
  esp_wifi_set_promiscuous(true);
  esp_wifi_set_channel(1, WIFI_SECOND_CHAN_NONE);
  esp_wifi_set_promiscuous(false);

  uint8_t mac[6];
  esp_read_mac(mac, ESP_MAC_WIFI_STA);
  Serial.printf("\nMi MAC (emisor): %02X:%02X:%02X:%02X:%02X:%02X\n",
                mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error al iniciar ESP-NOW");
    return;
  }
  esp_now_register_send_cb(onSent);

  esp_now_peer_info_t peerInfo = {};
  memcpy(peerInfo.peer_addr, receiverMac, 6);
  peerInfo.channel = 1;
  peerInfo.encrypt = false;

  if (esp_now_add_peer(&peerInfo) != ESP_OK) {
    Serial.println("Error al agregar el peer");
    return;
  }
  Serial.println("ESP-NOW listo, enviando cada 2 segundos...");
}

void loop() {
  strcpy(outgoing.text, "Hola desde la Mac");
  outgoing.counter = counter++;

  esp_err_t result = esp_now_send(receiverMac, (uint8_t *)&outgoing, sizeof(outgoing));
  Serial.printf("Enviando #%lu ... ", (unsigned long)outgoing.counter);
  if (result != ESP_OK) {
    Serial.printf("error al enviar (código %d)\n", result);
  }

  delay(2000);
}





## Práctica 2: Comunicación con broadcast

**Objetivo:** enviar un mensaje a todas las placas en el alcance usando FF:FF:FF:FF:FF:FF.

**Diferencia clave:** en broadcast no hay ACK; "Enviado" no garantiza recepción.

**Código usando en src/main.cpp:**

#include <Arduino.h>
#include <WiFi.h>
#include <esp_wifi.h>
#include <esp_now.h>
#include <esp_mac.h>

// Dirección de broadcast: llega a todas las placas que estén escuchando
uint8_t broadcastMac[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};

typedef struct struct_message {
  char text[32];
  uint32_t counter;
} struct_message;

struct_message outgoing;
uint32_t counter = 0;

#if ESP_ARDUINO_VERSION >= ESP_ARDUINO_VERSION_VAL(3, 3, 0)
void onSent(const wifi_tx_info_t *info, esp_now_send_status_t status) {
#else
void onSent(const uint8_t *mac, esp_now_send_status_t status) {
#endif
  // En broadcast no hay ACK: esto solo indica que el mensaje salió
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "  -> Enviado (broadcast)" : "  -> Error al enviar");
}

void setup() {
  Serial.begin(115200);
  delay(3000);

  WiFi.mode(WIFI_STA);
  delay(100);

  esp_wifi_set_promiscuous(true);
  esp_wifi_set_channel(1, WIFI_SECOND_CHAN_NONE);
  esp_wifi_set_promiscuous(false);

  uint8_t mac[6];
  esp_read_mac(mac, ESP_MAC_WIFI_STA);
  Serial.printf("\nMi MAC (emisor broadcast): %02X:%02X:%02X:%02X:%02X:%02X\n",
                mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error al iniciar ESP-NOW");
    return;
  }
  esp_now_register_send_cb(onSent);

  esp_now_peer_info_t peerInfo = {};
  memcpy(peerInfo.peer_addr, broadcastMac, 6);
  peerInfo.channel = 1;
  peerInfo.encrypt = false;  // broadcast no soporta encripción

  if (esp_now_add_peer(&peerInfo) != ESP_OK) {
    Serial.println("Error al agregar el peer de broadcast");
    return;
  }
  Serial.println("Broadcast listo, enviando cada 2 segundos...");
}

void loop() {
  strcpy(outgoing.text, "Broadcast desde la Mac");
  outgoing.counter = counter++;

  esp_err_t result = esp_now_send(broadcastMac, (uint8_t *)&outgoing, sizeof(outgoing));
  Serial.printf("Enviando broadcast #%lu ... ", (unsigned long)outgoing.counter);
  if (result != ESP_OK) {
    Serial.printf("error al enviar (código %d)\n", result);
  }

  delay(2000);
}


## Práctica 3: Comunicación bidireccional

**Código usando en src/main.cpp:**

#include <Arduino.h>
#include <WiFi.h>
#include <esp_wifi.h>
#include <esp_now.h>
#include <esp_mac.h>

// ===== CONFIGURACIÓN: deja activa SOLO UNA de las dos líneas =====
#define SOY_MAC          // Mac: déjala así
// #define SOY_WINDOWS   // Windows: comenta la de arriba y quita los // de esta
// =================================================================

#if defined(SOY_MAC)
  uint8_t peerMac[] = {0x68, 0xEE, 0x8F, 0x4C, 0x45, 0xF0};  // MAC de la Windows
  const char *miNombre = "Mac";
#elif defined(SOY_WINDOWS)
  uint8_t peerMac[] = {0x7C, 0x4F, 0xAD, 0xB7, 0x71, 0x18};  // MAC de la Mac
  const char *miNombre = "Windows";
#else
  #error "Define SOY_MAC o SOY_WINDOWS"
#endif

typedef struct struct_message {
  char from[16];
  char text[32];
  uint32_t counter;
} struct_message;

struct_message outgoing;
struct_message incoming;
uint32_t counter = 0;
unsigned long lastSend = 0;

#if ESP_ARDUINO_VERSION >= ESP_ARDUINO_VERSION_VAL(3, 3, 0)
void onSent(const wifi_tx_info_t *info, esp_now_send_status_t status) {
#else
void onSent(const uint8_t *mac, esp_now_send_status_t status) {
#endif
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "  -> Entregado" : "  -> Falló la entrega");
}

#if ESP_ARDUINO_VERSION_MAJOR >= 3
void onReceive(const esp_now_recv_info_t *info, const uint8_t *data, int len) {
  const uint8_t *mac = info->src_addr;
#else
void onReceive(const uint8_t *mac, const uint8_t *data, int len) {
#endif
  if (len != sizeof(incoming)) {
    Serial.printf("Tamaño inesperado: %d bytes\n", len);
    return;
  }
  memcpy(&incoming, data, sizeof(incoming));
  Serial.printf("[RECIBIDO] de %s (%02X:%02X:%02X:%02X:%02X:%02X) | \"%s\" | contador: %lu\n",
                incoming.from, mac[0], mac[1], mac[2], mac[3], mac[4], mac[5],
                incoming.text, (unsigned long)incoming.counter);
}

void setup() {
  Serial.begin(115200);
  delay(3000);

  WiFi.mode(WIFI_STA);
  delay(100);

  esp_wifi_set_promiscuous(true);
  esp_wifi_set_channel(1, WIFI_SECOND_CHAN_NONE);
  esp_wifi_set_promiscuous(false);

  uint8_t mac[6];
  esp_read_mac(mac, ESP_MAC_WIFI_STA);
  Serial.printf("\nSoy %s | Mi MAC: %02X:%02X:%02X:%02X:%02X:%02X\n",
                miNombre, mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error al iniciar ESP-NOW");
    return;
  }
  esp_now_register_send_cb(onSent);
  esp_now_register_recv_cb(onReceive);

  esp_now_peer_info_t peerInfo = {};
  memcpy(peerInfo.peer_addr, peerMac, 6);
  peerInfo.channel = 1;
  peerInfo.encrypt = false;

  if (esp_now_add_peer(&peerInfo) != ESP_OK) {
    Serial.println("Error al agregar el peer");
    return;
  }
  Serial.println("ESP-NOW listo: enviando y recibiendo...");
}

void loop() {
  if (millis() - lastSend >= 2000) {
    lastSend = millis();

    strncpy(outgoing.from, miNombre, sizeof(outgoing.from));
    strncpy(outgoing.text, "Hola desde el otro lado", sizeof(outgoing.text));
    outgoing.counter = counter++;

    Serial.printf("[ENVIANDO] #%lu ... ", (unsigned long)outgoing.counter);
    esp_err_t result = esp_now_send(peerMac, (uint8_t *)&outgoing, sizeof(outgoing));
    if (result != ESP_OK) {
      Serial.printf("error al enviar (código %d)\n", result);
    }
  }
}



## Práctica 4: Comunicación con encripción

**Código usando en src/main.cpp:**

#include <Arduino.h>
#include <WiFi.h>
#include <esp_wifi.h>
#include <esp_now.h>
#include <esp_mac.h>

// ===== CONFIGURACIÓN: deja activa SOLO UNA de las dos líneas =====
#define SOY_MAC          // Mac: déjala así
// #define SOY_WINDOWS   // Windows: comenta la de arriba y quita los // de esta
// =================================================================

// ===== LLAVES: deben ser IDÉNTICAS en las dos placas y tener EXACTAMENTE 16 caracteres =====
static const uint8_t PMK_KEY[16] = {'p','m','k','1','2','3','4','5','6','7','8','9','0','1','2','3'};
static const uint8_t LMK_KEY[16] = {'l','m','k','1','2','3','4','5','6','7','8','9','0','1','2','3'};
// ============================================================================================

#if defined(SOY_MAC)
  uint8_t peerMac[] = {0x68, 0xEE, 0x8F, 0x4C, 0x45, 0xF0};  // MAC de la Windows
  const char *miNombre = "Mac";
#elif defined(SOY_WINDOWS)
  uint8_t peerMac[] = {0x7C, 0x4F, 0xAD, 0xB7, 0x71, 0x18};  // MAC de la Mac
  const char *miNombre = "Windows";
#else
  #error "Define SOY_MAC o SOY_WINDOWS"
#endif

typedef struct struct_message {
  char from[16];
  char text[32];
  uint32_t counter;
} struct_message;

struct_message outgoing;
struct_message incoming;
uint32_t counter = 0;
unsigned long lastSend = 0;

#if ESP_ARDUINO_VERSION >= ESP_ARDUINO_VERSION_VAL(3, 3, 0)
void onSent(const wifi_tx_info_t *info, esp_now_send_status_t status) {
#else
void onSent(const uint8_t *mac, esp_now_send_status_t status) {
#endif
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "  -> Entregado (cifrado)" : "  -> Falló la entrega");
}

#if ESP_ARDUINO_VERSION_MAJOR >= 3
void onReceive(const esp_now_recv_info_t *info, const uint8_t *data, int len) {
  const uint8_t *mac = info->src_addr;
#else
void onReceive(const uint8_t *mac, const uint8_t *data, int len) {
#endif
  if (len != sizeof(incoming)) {
    Serial.printf("Tamaño inesperado: %d bytes\n", len);
    return;
  }
  memcpy(&incoming, data, sizeof(incoming));
  Serial.printf("[RECIBIDO] de %s (%02X:%02X:%02X:%02X:%02X:%02X) | \"%s\" | contador: %lu\n",
                incoming.from, mac[0], mac[1], mac[2], mac[3], mac[4], mac[5],
                incoming.text, (unsigned long)incoming.counter);
}

void setup() {
  Serial.begin(115200);
  delay(3000);

  WiFi.mode(WIFI_STA);
  delay(100);

  esp_wifi_set_promiscuous(true);
  esp_wifi_set_channel(1, WIFI_SECOND_CHAN_NONE);
  esp_wifi_set_promiscuous(false);

  uint8_t mac[6];
  esp_read_mac(mac, ESP_MAC_WIFI_STA);
  Serial.printf("\nSoy %s | Mi MAC: %02X:%02X:%02X:%02X:%02X:%02X\n",
                miNombre, mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);
  Serial.printf("PMK: %.16s | LMK: %.16s\n", (const char *)PMK_KEY, (const char *)LMK_KEY);

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error al iniciar ESP-NOW");
    return;
  }

  // Fijar la PMK (después de init y antes de agregar peers)
  if (esp_now_set_pmk(PMK_KEY) != ESP_OK) {
    Serial.println("Error al fijar la PMK");
    return;
  }

  esp_now_register_send_cb(onSent);
  esp_now_register_recv_cb(onReceive);

  // Registrar al peer CON encripción
  esp_now_peer_info_t peerInfo = {};
  memcpy(peerInfo.peer_addr, peerMac, 6);
  peerInfo.channel = 1;
  peerInfo.encrypt = true;
  memcpy(peerInfo.lmk, LMK_KEY, 16);

  if (esp_now_add_peer(&peerInfo) != ESP_OK) {
    Serial.println("Error al agregar el peer encriptado");
    return;
  }
  Serial.println("ESP-NOW cifrado listo: enviando y recibiendo...");
}

void loop() {
  if (millis() - lastSend >= 2000) {
    lastSend = millis();

    strncpy(outgoing.from, miNombre, sizeof(outgoing.from));
    strncpy(outgoing.text, "Mensaje cifrado", sizeof(outgoing.text));
    outgoing.counter = counter++;

    Serial.printf("[ENVIANDO] #%lu ... ", (unsigned long)outgoing.counter);
    esp_err_t result = esp_now_send(peerMac, (uint8_t *)&outgoing, sizeof(outgoing));
    if (result != ESP_OK) {
      Serial.printf("error al enviar (código %d)\n", result);
    }
  }
}
