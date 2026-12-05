# Configuración del Canal en ThingSpeak

- Nombre del canal: Pastillero Inteligente - S
- Channel ID: 3610186
- Campo configurado: Field 1 -> Distancia(m)

## Correspondencia de variables y ejemplo de payload
- Variable en Home Assistant: states('sensor.distancia_modulo_control')
- Campo destino en ThingSpeak: field1

Ejemplo de payload HTTP POST (sin API Key real):
api_key=TU_THINGSPEAK_WRITE_API_KEY&field1=0.21
