# 🌊 BlueSonar

🇬🇧 [English](README.md) · 🇪🇸 Español

> ℹ️ La versión en inglés incluye además el hardware disponible y la configuración de Raspberry Pi OS.

## Sistema inteligente de monitorización acústica submarina para entornos portuarios

> **Escuchar para proteger.**
>
> BlueSonar convierte el ruido submarino, invisible para la mayoría de nosotros, en datos que los puertos pueden medir, analizar y utilizar para tomar mejores decisiones.

---

<p align="center">
  <strong>MEDIR · ENTENDER · GESTIONAR · REDUCIR</strong>
</p>

---

## 🎯 El problema

Los puertos monitorizan cada vez más variables: calidad del agua, calidad del aire, meteorología, tráfico marítimo, consumo energético...

Sin embargo, existe una variable ambiental que permanece en gran medida invisible:

### 🔊 El ruido submarino

Los motores, hélices, maniobras, dragados y otras actividades portuarias generan ruido bajo el agua.

Este ruido puede afectar al comportamiento y al bienestar de la fauna marina, especialmente en entornos confinados como marinas deportivas y puertos pesqueros.

El problema es sencillo:

> **No podemos reducir aquello que no medimos.**

BlueSonar nace para proporcionar esa capacidad de medición.

---

# 💡 La solución

BlueSonar es un sistema IoT de monitorización acústica submarina diseñado específicamente para entornos portuarios.

El sistema combina:

- 🎙️ Hidrófonos submarinos
- ⚡ Electrónica y adquisición de señal
- 🧠 Procesamiento digital de señal
- 📡 Conectividad IoT
- 🗄️ Almacenamiento de datos
- 📊 Dashboard de monitorización
- 🤖 Análisis inteligente de eventos
- 🌐 Arquitectura modular y escalable

### Arquitectura conceptual

```text
        🌊 ENTORNO SUBMARINO
                 │
                 ▼
          🎙️ HIDRÓFONO
                 │
                 ▼
       ⚡ ADQUISICIÓN DE SEÑAL
                 │
                 ▼
       🧠 PROCESAMIENTO DIGITAL
                 │
                 ▼
             📡 IoT
                 │
        ┌────────┴────────┐
        ▼                 ▼
   🗄️ BASE DE DATOS     📊 DASHBOARD
        │                 │
        └────────┬────────┘
                 ▼
       🔎 ANÁLISIS DE EVENTOS
                 │
                 ▼
        🚦 ALERTAS / INDICADORES
                 │
                 ▼
       🌱 GESTIÓN AMBIENTAL
```
