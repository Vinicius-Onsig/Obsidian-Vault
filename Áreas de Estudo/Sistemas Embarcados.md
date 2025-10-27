---
Categoria: Área de Estudo
Tipo:
  - "[[Hardware]]"
  - "[[Firmware]]"
  - "[[Software]]"
Profissões:
  - "[[Engenheiro de Sistemas Embarcados]]"
  - "[[Engenheiro de Firmware]]"
  - "[[Engenheiro Eletrônico]]"
  - "[[Engenheiro de Automação]]"
  - "[[Desenvolvedor de Software Embarcado]]"
  - "[[Desenvolvedor de Sistemas Embarcados]]"
  - "[[Especialista em IoT]]"
  - "[[Técnico em Eletrônica Digital e Microcontroladores]]"
Dificuldade: Alta
Linguagens:
  - "[[C]]"
  - "[[C++]]"
  - "[[Assembly]]"
  - "[[Python]]"
  - "[[Rust]]"
  - "[[Verilog / VHDL]]"
---

# ⚙️ Sistemas Embarcados

## 📌 Tipo da Área
**Tipo:** [[Hardware]] / [[Firmware]] / [[Software]]  
Sistemas embarcados são sistemas computacionais especializados projetados para executar tarefas específicas dentro de dispositivos eletrônicos. Eles combinam hardware e software (firmware) e estão presentes em automóveis, eletrodomésticos, dispositivos médicos, robôs, entre outros.

---

## 👨‍💻 Profissões Relacionadas
- [[Engenheiro de Sistemas Embarcados]]
- [[Engenheiro de Firmware]]
- [[Engenheiro Eletrônico]]
- [[Desenvolvedor de Software Embarcado]]
- [[Engenheiro de Automação]]
- [[Especialista em IoT]]
- [[Técnico em Eletrônica Digital e Microcontroladores]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Noções básicas úteis em automação, IoT e robótica educacional.
- **Nível 2 - Reforçado**: Necessário para quem desenvolve firmware, protótipos eletrônicos ou trabalha com hardware.
- **Nível 3 - Especializado**: Profissionais que atuam diretamente com dispositivos embarcados industriais, automotivos ou médicos.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Média — Requer conceitos de lógica digital e programação de baixo nível |
| **Intermediário** | Alta — Envolve hardware, software, tempo real e otimizações |
| **Avançado** | Muito Alta — Integração de sistemas complexos, desempenho crítico, RTOS, drivers e arquitetura de hardware específica |

---

## 💻 Linguagens de Programação Utilizadas
- **[[C]]** (principal linguagem para microcontroladores)
- **[[C++]]** (para sistemas embarcados mais complexos)
- **[[Assembly]]** (em casos de otimização extrema ou drivers)
- **[[Python]]** (em prototipagem e sistemas embarcados mais modernos com Linux)
- **[[Rust]]** (em sistemas embarcados seguros e modernos)
- **[[Verilog / VHDL]]** (quando o foco é em [[FPGA]] ou lógica reconfigurável)

---

## 🛠️ Ferramentas Comuns
- **Placas de prototipagem**: [[Arduino]], [[Raspberry Pi]], [[ESP32]], [[STM32]]
- **Ambientes de desenvolvimento**: [[PlatformIO]], [[Keil uVision]], [[MPLAB X]], [[STM32CubeIDE]]
- **Simuladores e depuradores**: [[Proteus]], [[QEMU]], [[GDB]], [[JTAG/SWD]]
- **Sistemas Operacionais de Tempo Real (RTOS)**: [[FreeRTOS]], [[Zephyr]], [[ChibiOS]]
- **Protocolos comuns**: [[UART]], [[SPI]], [[I2C]], [[CAN]], [[MQTT]], [[Modbus]]

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 2 a 3 meses com prototipagem (Arduino, ESP32, sensores básicos) |
| **Intermediário** | 4 a 6 meses com foco em microcontroladores, RTOS, drivers e protocolos |
| **Avançado** | 1 ano ou mais com projetos industriais, firmware robusto e integração com hardware customizado |

---

## 🔹 Domínio Básico — Fundamentos e Hardware

1. **[[Introdução a Sistemas Embarcados]]**  
2. **[[Arquitetura de Microcontroladores]]**  
   - [[CPU (ARM Cortex-M, AVR, PIC)]]  
   - [[Memória (Flash, RAM, EEPROM)]]  
   - [[Periféricos (GPIO, ADC, Timers)]]  
3. **[[Placas de Desenvolvimento]]**  
   - [[Arduino Uno/Mega]]  
   - [[STM32 Nucleo/Discovery]]  
   - [[ESP32/ESP8266]]  
   - [[Raspberry Pi Pico]]  
4. **[[Ambientes de Desenvolvimento]]**  
   - [[IDE Arduino]]  
   - [[PlatformIO]]  
   - [[STM32CubeIDE]]  
   - [[Mbed Studio]]  
5. **[[Linguagens e Toolchains]]**  
   - [[C/C++ para Embarcados]]  
   - [[Assembler (ARM, AVR)]]  
   - [[Makefiles e CMake]]  

---

## 🔸 Domínio Intermediário — Comunicação e Sistemas Operacionais

1. **[[Protocolos de Comunicação]]**  
   - [[UART/Serial]]  
   - [[I²C]]  
   - [[SPI]]  
   - [[CAN Bus]]  
2. **[[Sensores e Atuadores]]**  
   - [[Sensores de Temperatura/Umidade]]  
   - [[IMU (MPU6050)]]  
   - [[Servomotores e Drivers de Motor]]  
3. **[[Sistemas Operacionais Embarcados]]**  
   - [[FreeRTOS]]: tasks, queues, mutexes  
   - [[Zephyr RTOS]]: subsistemas, drivers  
   - [[RIOT OS]] e [[Chibios]]  
4. **[[Gerenciamento de Energia]]**  
   - [[Modos de Baixo Consumo]]  
   - [[Sleep/Wake-Up]]  
   - [[Baterias e Supercaps]]  
5. **[[Ferramentas de Depuração]]**  
   - [[SWD/JTAG]]  
   - [[Logic Analyzer]]  
   - [[Osciloscópio]] e [[Multímetro]]  

---

## 🔺 Domínio Avançado — Projetos Complexos e Integração

1. **[[Design de Hardware Personalizado]]**  
   - [[Esquemáticos e PCBs]] (Eagle, KiCad)  
   - [[Seleção de Componentes]] e [[Footprints]]  
   - [[Layout de Alto Desempenho]]  
2. **[[Protocolos de Rede em Embarcados]]**  
   - [[Ethernet (LWIP)]]  
   - [[MQTT/CoAP em dispositivos]]  
   - [[LoRaWAN/Thread em sensores]]  
3. **[[Segurança em Embarcados]]**  
   - [[Boot Seguro (Secure Boot)]]  
   - [[Criptografia de Firmware (AES, RSA)]]  
   - [[TPM e Secure Element]]  
4. **[[Machine Learning em Edge]]**  
   - [[TinyML]] com [[TensorFlow Lite Micro]]  
   - [[Optimização de Modelos]] e quantização  
   - [[Edge Impulse]] e [[MicroTVM]]  
5. **[[Integração com Nuvem e IoT]]**  
   - [[AWS IoT Greengrass]]  
   - [[Azure IoT Edge]]  
   - [[Protocolos de Telemetria]] e [[OTA Updates]]  

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[FPGA em Embarcados]]** (SoC, VHDL/Verilog)  
- **[[RISC-V]]** e ecossistema aberto  
- **[[Redes Mesh de Sensores]]**  
- **[[Digital Twins para Embarcados]]**  
- **[[Arquiteturas Heterogêneas]]** (CPU + DSP + NPU)  
- **[[5G e C-V2X]]** para sistemas veiculares  

---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[IoT e conectividade (com ou sem fio)]]
- [[Robótica e automação embarcada]]
- [[Veículos autônomos e automação automotiva]]
- [[Sistemas médicos embarcados]]
- [[Sistemas embarcados com Linux (Yocto, Buildroot)]]
- [[Arquitetura de hardware (FPGA, ASIC, SoC)]]

### Profissões Associadas:
- [[Engenheiro de Sistemas Embarcados]]
- [[Engenheiro de Firmware]]
- [[Engenheiro de IoT]]
- [[Engenheiro de Robótica]]
- [[Especialista em Sistemas de Tempo Real]]
- [[Arquiteto de Hardware e SoC]]

---
