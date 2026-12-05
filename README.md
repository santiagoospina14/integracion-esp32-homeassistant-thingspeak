# Integración ESP32 + Home Assistant + ThingSpeak — Pastillero Inteligente (IE8322)

## 1. Objetivo
Implementar y validar la retransmisión de variables físicas adquiridas por un nodo ESP32 con ESPHome hacia Home Assistant y posteriormente hacia ThingSpeak mediante solicitudes HTTP POST.

## 2. Arquitectura del sistema
ESP32 (ESPHome) -> Home Assistant (Entidad de sensor + Automatización + HTTP POST) -> ThingSpeak (Canal 3610186, Campo 1: Distancia(m))

## 3. Procedimiento de implementación
1. Configuración del nodo ESP32 en ESPHome con sensor ultrasónico y conexión local con Home Assistant.
2. Verificación del sensor de distancia en Home Assistant y configuración del envío HTTP POST hacia ThingSpeak.
3. Creación del canal Pastillero Inteligente - S (3610186) y validación de recepción de datos y marcas de tiempo.

## 4. Resultados y conclusiones
Se verificó la lectura de distancia, la integración en Home Assistant y la llegada de datos al canal de ThingSpeak.

## 5. Guía de navegación del repositorio
- ESPHome/esp32_esphome.yaml: Configuración del ESP32 sin credenciales reales.
- HOME_ASSISTANT/: configuration.yaml, automations.yaml, scripts.yaml y rest_command.yaml.
- THINGSPEAK/channel_configuration.md: Detalle del canal, campos y ejemplo de payload.
- THINGSPEAK/screenshots/: Capturas de configuración, visualización y registro en ThingSpeak.
- EVIDENCIAS/: Capturas de operación del sistema y validación integral.
- secrets.yaml.example y .gitignore: Plantilla de secretos y exclusión de archivos sensibles.
