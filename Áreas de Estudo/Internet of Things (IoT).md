# 🌐 Internet das Coisas (IoT)

## 📌 Tipo da Área
**Tipo:** [[Hardware]] / [[Firmware]] / [[Software]] / [[Infraestrutura]]  
A área de IoT conecta dispositivos físicos à internet, permitindo monitoramento, automação e troca de dados em tempo real. Envolve sensores, microcontroladores, redes de comunicação, coleta de dados e integração com sistemas na nuvem ou locais.

---

## 👨‍💻 Profissões Relacionadas
- [[Engenheiro de IoT]]
- [[Desenvolvedor de Firmware]]
- [[Engenheiro de Sistemas Embarcados]]
- [[Cientista/Engenheiro de Dados]] (em projetos com sensores)
- [[Arquiteto de Soluções IoT]]
- [[Especialista em Redes Sem Fio]]
- [[Engenheiro de Automação]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Conceitos úteis em automação residencial, projetos educacionais e prototipagem.
- **Nível 2 - Reforçado**: Necessário para profissionais que desenvolvem ou mantêm soluções conectadas.
- **Nível 3 - Especializado**: Profissionais que atuam em projetos industriais, automotivos, médicos ou urbanos de larga escala.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Média — Requer conhecimentos básicos de hardware, sensores e programação |
| **Intermediário** | Alta — Envolve redes, protocolos, firmware e integração com sistemas web |
| **Avançado** | Muito Alta — Exige domínio de segurança, sistemas distribuídos e arquiteturas escaláveis |

---

## 💻 Linguagens de Programação Utilizadas
- **[[C]]/[[cpp|C++]]** (para microcontroladores como [[ESP32]], [[STM32]])
- **[[Python]]** (em [[Raspberry Pi]], protótipos, servidores)
- **[[JavaScript]] ([[Node.js]])** (para backends leves e comunicação em tempo real)
- **[[MicroPython]]** (em dispositivos pequenos)
- **[[Rust]]** (para sistemas embarcados seguros)
- **[[GoLang]]** (para APIs, brokers e serviços em nuvem)
- **[[SQL]]/[[NoSQL]]** (armazenamento de dados)

---

## 🛠️ Ferramentas Comuns
- **Placas/Hardware**: [[Arduino]], [[ESP32]], [[STM32]], [[Raspberry Pi]], [[BeagleBone]]
- **Protocolos**: [[MQTT]], [[CoAP]], [[HTTP]], [[BLE]], [[ZigBee]], [[LoRa]], [[NB-IoT]]
- **Nuvem**: [[AWS IoT Core]], [[Azure IoT Hub]], [[Google Cloud IoT]]
- **Backends leves**: [[Node-RED]], [[Mosquitto]] (broker [[MQTT]]), [[Flask]]
- **Ambientes de desenvolvimento**: [[PlatformIO]], [[Arduino IDE]], [[Thonny]], [[VS Code]]
- **Monitoramento**: [[Grafana]], [[Prometheus]], [[InfluxDB]]
- **Simuladores e dashboards**: [[ThingsBoard]], [[Ubidots]], [[Blynk]]

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 1 a 2 meses com kits de prototipagem e sensores |
| **Intermediário** | 4 a 6 meses com integração de sensores, comunicação e backend |
| **Avançado** | 1 ano ou mais com foco em segurança, conectividade industrial e escalabilidade |

---


## 🔹 Domínio Básico — Fundamentos e Dispositivos

1. **[[O que é IoT]]**  
2. **[[Arquitetura de 3 Camadas em IoT]]**  
   - [[Camada de Dispositivo]] → sensores & atuadores  
   - [[Camada de Gateway]] → pré-processamento, segurança  
   - [[Camada de Nuvem]] → armazenamento, análise  
3. **[[Placas e Módulos Básicos]]**  
   - [[Arduino Uno]], [[Arduino Mega]], [[ESP8266]], [[ESP32]]  
   - [[Raspberry Pi Zero]], [[Raspberry Pi 4]]  
   - [[BeagleBone Black]], [[Particle Photon]]  
4. **[[Sensores e Atuadores]]**  
   - [[Sensores de Temperatura]]: DHT11, DHT22, DS18B20  
   - [[Sensores de Umidade]], [[Sensor de Luz (LDR)]]  
   - [[Acelerômetro (MPU6050)]], [[Giroscópio]]  
   - [[Relé]], [[Motores DC]], [[Servos]], [[LEDs inteligentes]]  
5. **[[Protocolos de Comunicação Básicos]]**  
   - [[Wi‑Fi]]: configuração, power saving modes  
   - [[Bluetooth Low Energy (BLE)]]: GATT, perfis  
   - [[Zigbee]] e [[Thread]] (rede mesh)  
   - [[LoRa]] / [[LoRaWAN]] (long-range, low-power)

---

## 🔸 Domínio Intermediário — Conectividade e Processamento

1. **[[Protocolos de Mensageria]]**  
   - [[MQTT]]: tópicos, QoS, retenção, autenticação  
   - [[CoAP]]: métodos RESTful, DTLS  
   - [[AMQP]] e [[Kafka on IoT]]  
2. **[[Edge Computing]]**  
   - [[Conceito de Edge vs Fog]]  
   - [[Gateways IoT]]: [[Raspberry Pi como Gateway]], [[NVIDIA Jetson]]  
   - [[Open Horizon]], [[KubeEdge]]  
3. **[[Sistemas Operacionais Embarcados]]**  
   - [[FreeRTOS]]: tasks, queues, timers  
   - [[Zephyr Project]]: subsistemas, segurança  
   - [[Mbed OS]], [[RIOT OS]]  
4. **[[Plataformas IoT em Nuvem]]**  
   - [[AWS IoT Core]]: regras, shadows, Greengrass  
   - [[Azure IoT Hub]] e [[Azure IoT Edge]]  
   - [[Google Cloud IoT Core]] e [[Cloud Functions]]  
   - [[IBM Watson IoT]] e [[ThingSpeak]]  
5. **[[Banco de Dados para IoT]]**  
   - [[Time Series DB]]: [[InfluxDB]], [[TimescaleDB]]  
   - [[NoSQL]]: [[MongoDB Atlas]], [[DynamoDB]]  
   - [[Stream Processing]]: [[Apache Kafka]], [[AWS Kinesis]]  
   - [[Grafana]] para visualização de séries temporais

---

## 🔺 Domínio Avançado — Escalabilidade, Segurança e IA no Edge

1. **[[Arquitetura de Microsserviços para IoT]]**  
   - [[Domain-Driven Design]] e bounded contexts  
   - [[Service Mesh]]: Istio, Linkerd  
   - [[API Gateway]]: Kong, Ambassador  
2. **[[Message Brokers em Escala]]**  
   - [[EMQX]]: clustering, plugins  
   - [[Apache Kafka]] em cluster  
   - [[RabbitMQ]] com MQTT plugin  
3. **[[Segurança Avançada em IoT]]**  
   - [[Mutual TLS (mTLS)]]  
   - [[PKI]]: certificados X.509, AC  
   - [[TPM]] e [[Secure Element]]  
   - [[OWASP IoT Top Ten]]  
4. **[[Over‑the‑Air (OTA) Updates]]**  
   - [[Design de firmware OTA]]  
   - [[Mecanismos de rollback]]  
   - [[Mender]] e [[Balena]]  
5. **[[TinyML e IA no Edge]]**  
   - [[TensorFlow Lite]] e quantização  
   - [[Edge Impulse]]: coleta de dados e deployment  
   - [[MicroTVM]] e otimização de modelos  
6. **[[Digital Twins]]**  
   - [[Modelagem de gêmeos digitais]]  
   - [[DT em simulação de fábrica]]  
   - [[Integration com CAD/BIM]]  

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[5G e NB‑IoT]]**: slicing, URLLC  
- **[[Matter (Connectivity Standard)]]**  
- **[[Sigfox]]** e [[LoRaWAN]]  
- **[[Industrial IoT (IIoT)]]**: [[OPC UA]], [[Profinet]]  
- **[[Mesh Networking]]**: Thread, Zigbee, Bluetooth Mesh  
- **[[Sustainability e Green IoT]]**: energy harvesting, low-power design  
- **[[Quantum IoT]]** (futuro): segurança quântica, sensores quânticos


---

## 🎯 Áreas de Especialização
### Possíveis Tópicos:
- [[Automação Residencial e Predial]]
- [[Indústria 4.0 (IoT Industrial)]]
- [[Cidades Inteligentes]]
- [[Saúde conectada (eHealth)]]
- [[Agricultura de Precisão]]
- [[Redes LPWAN]] ([[LoRaWAN]], [[NB-IoT]])
- [[Edge Computing e arquiteturas híbridas]]

### Profissões Associadas:
- [[Engenheiro de IoT Industrial]]
- [[Especialista em Segurança para Dispositivos Conectados]]
- [[Arquiteto de Soluções IoT]]
- [[Engenheiro de Redes para IoT]]
- [[Desenvolvedor de Sistemas Embarcados Conectados]]
- [[Consultor de Automação Inteligente]]

---
