# 5. Interfaces y Conexiones
| **Interfaz** | **Naturaleza** | **Tecnología / Estándar** | **Componentes Conectados** | **Dirección** | **Señales / Datos** |
|---|---|---|---|---|---|
| Entrada ATX | Física / Eléctrica | Conector Molex Mini-Fit Jr. 24-pin | Fuente ATX ↔ PCB PDU | Bidireccional | +12V, +5V, +5VSB, GND, PS_ON# (OUT), PWR_OK (IN) |
| Salidas Potencia (x8) | Física / Eléctrica | Phoenix PT 1,5/2-3,5 | eFuses → DUTs | Unidireccional | 2x (+12V_OUT_n, GND), 6x (+5V_OUT_n, GND) |
| Red Ethernet | Física / Red | IEEE 802.3 10BASE-T / 100BASE-TX (RJ45) | W5100-L ↔ Switch / Red LAN | Bidireccional | Pares diferenciales TX±, RX± aislados magnéticamente |
| Bus Control Red | Lógica | SPI Modo 0 / Modo 3 | RP2354 ↔ W5500 | Bidireccional | SCLK, MOSI, MISO, CSn, INTn, RSTn |
| Puertos Serie (x8) | Física / Eléctrica | UART TTL (3.3 V / 5 V) | RP2354 ↔ Level Shifter ↔ DUTs | Full-Duplex | TX, RX, GND |
| Control eFuses (x8) | Lógica | GPIO Digital (3.3 V) | RP2354 ↔ 8x eFuses | Bidireccional | 8x EN_n (OUT), 8x FLT_n# (IN con pull-up) |
| Telemetría Corriente | Analógica + Digital | Analógica 0–3.3 V + Selector 3-bit | 8x INA180A3 → MUX → RP2354 | Unidireccional | 8x V_IMON_n → ADC_IN, MUX_S[0..2] |