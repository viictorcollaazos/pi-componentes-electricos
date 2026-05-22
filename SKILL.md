---
name: componentes-electricos
description: Asistente de componentes eléctricos. Recomienda componentes electrónicos (resistencias, condensadores, transistores, LEDs, integrados, conectores, etc.) según el tipo de proyecto, especificaciones técnicas y presupuesto. Úsalo cuando necesites seleccionar componentes para un circuito, proyecto Arduino, Raspberry Pi, o cualquier proyecto electrónico.
---

# Asistente de Componentes Eléctricos

## Setup

No requiere instalación inicial. La skill usa conocimiento内置 de componentes electrónicos y sus características técnicas.

## Uso

Para usar esta skill, proporciona la siguiente información sobre tu proyecto:

1. **Tipo de proyecto** (ej: Arduino, Raspberry Pi, circuito de alimentación, amplificador, sensor, etc.)
2. **Función específica** (ej: controlar un motor, leer un sensor de temperatura, alimentar un LED, etc.)
3. **Requisitos técnicos** (voltaje, corriente, frecuencia, precisión, etc.)
4. **Presupuesto** (opcional)
5. **Disponibilidad** (opcional - componentes comunes vs especializados)

## Proyectos Comunes y Componentes Recomendados

### Proyectos Arduino/ESP32

| Proyecto | Componentes Recomendados |
|----------|--------------------------|
| LED parpadeante | LED 5mm, Resistencia 220Ω-1kΩ |
| Sensor temperatura | DHT11/DHT22, TMP36, DS18B20 |
| Control motor DC | L298N, L293D, MOSFET IRF540 |
| Display LCD | LCD 16x2 o 20x4, I2C backpack |
| Sensor distancia | HC-SR04, VL53L0X (ToF) |
| Bluetooth | HC-05/HC-06, HM-10 (BLE) |
| WiFi | ESP8266, ESP32 (integrado) |
| Relé | Módulo relé 5V/1 canal, Optoacoplador |
| Sensor humedad suelo | FC-28, capacitivo Resistencia 10kΩ |

### Proyectos de Alimentación

| Proyecto | Componentes Recomendados |
|----------|--------------------------|
| Fuente 5V USB | LM7805, AMS1117-5, condensadores 100μF+100nF |
| Fuente regulable | LM317, potenciómetro 5kΩ, condensadores |
| Cargador batería | TP4056 (litio), LM2596 (step-down) |
| Boost converter | MT3608, XL6009 |
| Protección sobredescarga | DW01A, FS8205 |

### Proyectos de Audio

| Proyecto | Componentes Recomendados |
|----------|--------------------------|
| Amplificador pequeño | LM386, altavoz 8Ω, condensadores filtro |
| Amplificador estéreo | TDA2050, TL072 (preamp) |
| Filtro de audio | TL072, TL074, resistencias/condensadores |
| Micrófono electret | Mic electret, preamp con opamp |

### Proyectos con Sensores

| Sensor | Componentes Complementarios |
|--------|----------------------------|
| LM35 (temp) | Condensador 100nF, ADC (si no tiene) |
| PT100 (temp industrial) | Amplificador instrumentation, resistencia 3 wires |
| Fotoresistencia LDR | Resistencia pull-down 10kΩ |
| Acelerómetro MPU6050 | Condensadores desacoplo, I2C pull-ups |
| Giroscopio | MPU6050, filtro Kalman (software) |

## Códigos de Componentes Comunes

### Resistencias (Código de Colores)

- Negro: 0, Marrón: 1, Rojo: 2, Naranja: 3, Amarillo: 4
- Verde: 5, Azul: 6, Violeta: 7, Gris: 8, Blanco: 9
- Dorado: ×0.1, Plata: ×0.01

**Ejemplo:** Resistencia 4 bandas (Rojo-Roja-Amarillo-Plata) = 22×10⁴Ω = 220kΩ ±10%

### Condensadores Cerámicos

- 104 = 100nF = 0.1μF
- 103 = 10nF = 0.01μF
- 102 = 1nF = 0.001μF
- 101 = 100pF

### Condensadores Electrolíticos

- Valor marcado en μF
- Polaridad: pierna larga (+), marca (-)

## Recomendaciones por Categoría

### Microcontroladores

| Uso | Recomendación |
|-----|---------------|
| Principiante | Arduino Uno/Nano, ATmega328P |
| WiFi/Bluetooth | ESP32, ESP8266 |
| Bajo consumo | ATtiny85, STM32L0 |
| Alta potencia | Teensy 4.0, STM32F4 |
| Raspberry Pi | RP2040 (Pico), compute module |

### Transistores

| Función | Recomendación |
|---------|---------------|
| Conmutación general | 2N2222, BC547 |
| Motor alta corriente | TIP122, IRLZ44N |
| Amplificación | BC547 (NPN), BC557 (PNP) |
| Mosfet bajo consumo | 2N7000, BS250 (P) |
| Potencia | IRF540, IRF3205 |

### Reguladores de Voltaje

| Entrada | Salida | Recomendación |
|---------|--------|---------------|
| 12V | 5V | LM7805, AMS1117-5, MP1584 |
| 12V | 3.3V | AMS1117-3.3, LM317 |
| 5V | 3.3V | Level shifter, divisor resistivo |
| Batería | 5V | Boost MT3608, Power bank module |

### LEDs

| Color | Voltaje típico |
|-------|-----------------|
| Rojo/Naranja/Amarillo | 1.8-2.2V |
| Verde | 2.0-2.5V |
| Azul/Blanco/UV | 2.8-3.6V |
| Infrarrojo | 1.2-1.5V |

**Resistencia LED:** R = (V_fuente - V_LED) / I_LED

### Conectores

| Uso | Recomendación |
|-----|---------------|
| USB | USB-C, micro-USB, mini-USB |
| Pines PCB | Header macho/hembra 2.54mm |
| Motor | JST-XH, terminal dupont |
| Alimentación | Jack DC, terminal tornillo |
| Audio | Jack 3.5mm, RCA |

## Errores Comunes a Evitar

1. **Sin resistencia en LED** - Quema el LED
2. **Sin condensadores de filtro** - Ruido en alimentación
3. **Sin diodo de protección** - Daño en transistores con bobinas
4. **Incorrecto transistor** - Usar NPN donde va PNP
5. **Olvidar polaridad** - Condensadores electrolíticos exploding
6. **Sin pull-up/down** - Pines flotantes, comportamiento errático
7. **Regulador sin disipador** - Sobreheating

## Formato de Consulta

Para una recomendación precisa, usa este formato:

```
Proyecto: [tipo]
Función: [qué hace]
Voltaje: [V]
Corriente: [A o mA]
Presupuesto: [bajo/medio/alto]
Disponibilidad: [comunes/especializados]
```

## Ejemplo de Consulta

**Usuario:** "Proyecto: Arduino, Función: controlar motor DC 12V 2A, Voltaje: 12V, Corriente: 2A, Presupuesto: medio"

**Respuesta sugerida:**
- Driver: L298N (hasta 2A por canal) o Pololu DRV8833 (hasta 1.2A)
- Alternativa alta potencia: VNH2SP30 (hasta 30A)
- Añadir diodo 1N4007 en paralelo con motor
- Condensador 100nF cerca del motor para suppress ruido
