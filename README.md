# 🧉 El Termero

**Termómetro inteligente para agua de mate basado en ESP32**

El Termero es un dispositivo IoT que mide la temperatura del agua y avisa, mediante luces y sonidos, si está en el punto ideal para cebar mate (70 °C – 80 °C). Además registra las lecturas en la nube a través de Firebase.

---

## 📋 Tabla de contenidos

- [Descripción](#-descripción)
- [Características](#-características)
- [Componentes](#-componentes)
- [Esquema de conexiones](#-esquema-de-conexiones)
- [Instalación](#-instalación)
- [Configuración de Firebase](#-configuración-de-firebase)
- [Uso](#-uso)
- [Simulación en Wokwi](#-simulación-en-wokwi)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Autores](#-autores)

---

## 📖 Descripción

El mate requiere agua en un rango de temperatura específico: entre **70 °C y 80 °C**. Por debajo, la infusión queda aguada; por encima, se "cocina" la yerba y amarga. El Termero resuelve el problema midiendo la temperatura en tiempo real y comunicando el estado del agua de forma visual y sonora, sin que el usuario tenga que adivinar.

El sistema también sube cada lectura a una base de datos en la nube, lo que permite llevar un registro histórico de las mediciones.

---

## ✨ Características

- 🌡️ Medición de temperatura en tiempo real con sensor sumergible
- 🔵🟢🔴 Indicación visual por LEDs según el estado del agua
- 🔊 Alertas sonoras diferenciadas para cada estado
- 📺 Pantalla LCD que muestra la temperatura exacta
- ☁️ Registro de datos en Firebase Realtime Database vía WiFi

| Estado | Temperatura | LED | Sonido |
|--------|-------------|-----|--------|
| Agua fría | menor a 70 °C | 🔵 Azul | 2 pitidos graves |
| **Ideal** | **70 °C – 80 °C** | 🟢 Verde | melodía ascendente |
| Muy caliente | mayor a 80 °C | 🔴 Rojo | 3 pitidos agudos |

---

## 🔧 Componentes

| Componente | Cantidad | Descripción |
|------------|----------|-------------|
| ESP32 NodeMCU DevKit V1 | 1 | Microcontrolador con WiFi |
| Sensor DS18B20 (sumergible) | 1 | Mide la temperatura del agua |
| LED azul | 1 | Indicador de agua fría |
| LED verde | 1 | Indicador de temperatura ideal |
| LED rojo | 1 | Indicador de agua muy caliente |
| Resistencia 330 Ω | 3 | Una por cada LED |
| Resistencia 4.7 kΩ | 1 | Pull-up del sensor DS18B20 |
| Módulo buzzer (MH-FMD) | 1 | Emite las alertas sonoras |
| Pantalla LCD 16×2 con I2C | 1 | Muestra la temperatura |
| Protoboard | 1 | Montaje del circuito |
| Cables Dupont | varios | Conexiones |

---

## 🔌 Esquema de conexiones

| Componente | Pin del componente | Pin del ESP32 |
|------------|-------------------|---------------|
| DS18B20 | VCC | 3V3 |
| DS18B20 | GND | GND |
| DS18B20 | DATA | GPIO 4 |
| DS18B20 | (pull-up 4.7 kΩ entre DATA y VCC) | — |
| LED azul | Ánodo (+ 330 Ω) | GPIO 2 |
| LED verde | Ánodo (+ 330 Ω) | GPIO 15 |
| LED rojo | Ánodo (+ 330 Ω) | GPIO 5 |
| LEDs | Cátodo (−) | GND |
| Buzzer | I/O | GPIO 18 |
| Buzzer | VCC / GND | 3V3 / GND |
| LCD I2C | SDA | GPIO 21 |
| LCD I2C | SCL | GPIO 22 |
| LCD I2C | VCC / GND | 5V / GND |

> ⚠️ **Importante:** la resistencia de 4.7 kΩ entre DATA y VCC del DS18B20 es obligatoria. Sin ella el sensor devuelve −127 °C.

> ℹ️ El módulo buzzer MH-FMD se activa por nivel bajo (*low level trigger*). Si suena al revés de lo esperado, invertir la lógica en el código (`LOW` para activar).

---

## 💻 Instalación

### Requisitos

- [Arduino IDE](https://www.arduino.cc/en/software)
- Soporte para placas ESP32 en el Arduino IDE
- Driver USB **CP210x** (para que la PC reconozca el ESP32)

### Pasos

1. Clonar este repositorio:
   ```bash
   git clone https://github.com/usuario/el-termero.git
   ```

2. Instalar el soporte de ESP32 en el Arduino IDE:
   - Ir a **Archivo → Preferencias**
   - En "Gestor de URLs adicionales de tarjetas" agregar:
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
   - Ir a **Herramientas → Placa → Gestor de tarjetas**, buscar `esp32` e instalar.

3. Instalar las librerías necesarias desde el **Gestor de librerías**:
   - `OneWire` (by Paul Stoffregen)
   - `DallasTemperature` (by Miles Burton)
   - `LiquidCrystal I2C` (by Frank de Brabander)
   - `Firebase ESP Client` (by Mobizt)

4. Seleccionar la placa y el puerto:
   - **Placa:** `ESP32 Dev Module`
   - **Puerto:** el COM correspondiente al CP210x (ej. COM3)

5. Configurar las credenciales (ver siguiente sección) y subir el código con el botón **→**.

> 💡 Si al subir se queda en `Connecting...`, mantené presionado el botón **BOOT** del ESP32 hasta que empiece la carga.

---

## 🔥 Configuración de Firebase

1. Crear un proyecto en [Firebase Console](https://console.firebase.google.com).
2. Activar **Realtime Database** en modo de prueba.
3. Obtener la **API Key** y la **URL de la base de datos**.
4. Completar estas líneas en el código:

   ```cpp
   #define WIFI_SSID     "NOMBRE_DE_TU_WIFI"
   #define WIFI_PASSWORD "CONTRASEÑA_WIFI"
   #define API_KEY       "TU_API_KEY"
   #define DATABASE_URL  "https://tu-proyecto.firebaseio.com"
   ```

### Estructura de datos en Firebase

```
/termero
  /ultima_lectura
    temperatura: 74.5
    estado: "ideal"
    timestamp: 123456
  /historial
    /123456
      temperatura: 74.5
      estado: "ideal"
      timestamp: 123456
```

---

## ▶️ Uso

1. Conectar el ESP32 por USB o por fuente de 5V.
2. El LCD muestra la pantalla de bienvenida y luego la temperatura.
3. Sumergir la sonda del DS18B20 en el agua.
4. Observar la respuesta del sistema:
   - 🔵 LED azul + pitidos graves → el agua está fría
   - 🟢 LED verde + melodía → temperatura ideal, listo para cebar
   - 🔴 LED rojo + pitidos agudos → el agua está muy caliente
5. Las lecturas se registran automáticamente en Firebase cada 10 segundos.

---

## 🧪 Simulación en Wokwi

El proyecto incluye los archivos para simularlo en [Wokwi](https://wokwi.com) sin necesidad del hardware físico:

- `sketch.ino` — código adaptado para simulación (sin Firebase)
- `diagram.json` — circuito completo con protoboard
- `libraries.txt` — librerías requeridas

Para probar los estados, hacer clic en el sensor DS18B20 dentro de la simulación y cambiar la temperatura con el control deslizante:

| Temperatura de prueba | Resultado esperado |
|----------------------|--------------------|
| 60 °C | LED azul |
| 75 °C | LED verde |
| 85 °C | LED rojo |

---

## 📁 Estructura del proyecto

```
el-termero/
├── README.md
├── src/
│   └── termero.ino          # Código completo (con Firebase)
├── wokwi/
│   ├── sketch.ino           # Código para simulación
│   ├── diagram.json         # Circuito de Wokwi
│   └── libraries.txt        # Librerías
└── docs/
    ├── informe.pdf          # Documentación del proyecto
    └── diagrama_flujo.png   # Diagrama de flujo
```

---

## 👥 Autores

Proyecto integrador de Integración tecnológica— 2026

- Fabrizzio Nicolás Federico Bruno
- Michel Azar

---

## 📄 Licencia

Este proyecto se distribuye con fines educativos.
