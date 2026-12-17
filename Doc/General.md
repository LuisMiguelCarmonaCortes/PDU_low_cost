# 1. Visión General del Sistema
## 1.1 Principio de Funcionamiento
El sistema opera bajo una arquitectura de plano de control siempre activo separado del plano de potencia conmutado:
1. Al conectar la fuente ATX a la red eléctrica, el riel +5VSB alimenta un regulador reductor de $3.3\text{ V}$ que enciende el microcontrolador RP2354 y el controlador Ethernet W5100-L.
2. A través de Ethernet, el operador o sistema automatizado envía órdenes para activar la fuente ATX principal, mediante la línea PS_ON# y habilitar individualmente cualquiera de los 8 canales de salida mediante sus respectivos MOSFET .
3. Cada canal de salida dispone de un sensor de corriente high-side, el INA180A3, cuya salida analógica se enruta a través de un multiplexor analógico hacia el ADC del RP2354.
4. Paralelamente, el RP2354 gestiona 8 enlaces serie acondicionados mediante level shifters ($3.3\text{ V} \leftrightarrow 5\text{ V}$), puenteando el tráfico serie hacia la red Ethernet.
## 1.2 Subsistemas Principales
1. **Subsistema de Entrada y Gestión ATX:** Interfaz con conector ATX 24 pines, regulación de $3.3\text{ V}$ desde +5VSB y circuitos de control PS_ON# / PWR_OK.
2. **Subsistema de Distribución y Protección:** 2 canales de $+12\text{ V} / 1.5\text{ A}$ y 6 canales de $+5\text{ V} / 1.5\text{ A}$ con corte electrónico, control de salida y rearme automático.
3. **Subsistema de Telemetría:** 8 amplificadores de detección de corriente INA180A3, multiplexor analógico de 8:1, divisores de tensión para rieles y sensor térmico.
4. **Subsistema de Control y Red:** Microcontrolador RP2354 y controlador Ethernet hardware W5100-L con conector RJ45 magnetizado.
5. **Subsistema de Interfaz Serie:** 2 UARTs nativas + 6 UARTs implementadas por hardware programable, PIO, etapa de adaptación de niveles lógicos ($3.3\text{ V} / 5\text{ V}$) y conectores de campo.

# 2. Arquitectura del Sistema
## 2.1 Arquitectura Física vs. Arquitectura Lógica
- **Física:** Una única PCB bicapa con aislamiento físico de planos entre la zona de potencia y la zona digital/analógica sensible.
- **Arquitectura Lógica:** El RP2354 actúa como núcleo central de ejecución en doble núcleo:
    - **Core 0 (Plano de Red y Control):** Gestiona el bus SPI hacia el W5100-L y  el servidor TCP/UDP o HTTP/Web
    - **Core 1 (Plano Determinista de E/S y Telemetría):** Gestiona los buffers circulares DMA de las 8 interfaces UART, el barrido continuo del MUX analógico/ADC y  los comandos de control de potencia y GPIO hacia eFuses y ATX
## 2.2 Distribución de Responsabilidades
| **Dominio** | **Componente Responsable** | **Responsabilidad Técnica** |
|---|---|---|
| Alimentación Base | Fuente ATX +5VSB + Regulador 3.3 V | Mantener energizado el sistema de control con consumo mínimo en reposo. |
| Conmutación y Corte | 8x MOSFETS y 8x eFuses | Limitar corriente a ≈ 1.5 A, proteger contra cortocircuitos y aislar la carga por canal. |
| Medición de Corriente | 8x INA180A3 + MUX Analógico | Convertir la caída en la resistencia shunt a una tensión proporcional (100 V/V) y multiplexar al ADC. |
| Procesamiento Central | RP2354 | Ejecutar la lógica de control, gestionar 8 UARTs, muestrear el ADC y operar el stack de red. |
| Interfaz de Red | W5100-L | Descargar al MCU el procesamiento TCP/UDP/IP/ARP/ICMP mediante sockets hardware. |
| Adaptación Lógica | Level Shifters (3.3 V ↔ 5 V) | Garantizar la compatibilidad eléctrica entre los GPIOs de 3.3 V del RP2354 y los DUTs de 3.3 V/5 V. |