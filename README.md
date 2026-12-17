# 1. Introducción

## 1.1 Descripción General
El proyecto consiste en el diseño de una Unidad de Distribución de Energía Inteligente (Smart PDU) en formato PCB personalizada, integrada con un concentrador de puertos serie (8x UART) y un subsistema de telemetría en tiempo real (Health Monitoring). El sistema toma energía de una fuente de alimentación estándar de PC (ATX) y distribuye potencia conmutada y protegida electrónicamente hacia múltiples sistemas, permitiendo además su depuración y control remoto a través de una interfaz Ethernet.

## 1.2 Objetivos
- **Distribución de energía controlada:** Proveer 2 salidas independientes de $+12\text{ V}$, hasta $1.5\text{ A}$ cada una y 6 salidas independientes de $+5\text{ V}$, hasta $1.5\text{ A}$ cada una con capacidad de encendido, apagado y rearme remoto por canal.
- **Protección electrónica activa:** Sustituir fusibles térmicos convencionales por eFuses para garantizar corte ultrarrápido ante sobrecorrientes o cortocircuitos y recuperación controlada sin intervención física.
- **Acceso consola centralizado:** Exponer 8 interfaces UART independientes hacia el microcontrolador principal para leer logs y enviar comandos a placas heterogéneas (ESP32, ESP-12F, Arduino, Raspberry Pi, Orange Pi, etc.).
- **Monitorización continua (Health Monitoring):** Supervisar en tiempo real el consumo de corriente por canal, el estado de fallo de los eFuses, las tensiones de los rieles ATX y la temperatura de la PCB.
- **Operación remota permanente:** Mantener activo el plano de control (MCU + Ethernet) mediante el riel de standby (+5VSB) incluso cuando los rieles principales de potencia estén apagados.