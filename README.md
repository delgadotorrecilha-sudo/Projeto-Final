# SEL0337 – Projeto Final | Parte 1: Caracterização de Sistema Embarcado

**Produto:** Sonoff BASICR2 (interruptor inteligente Wi-Fi)

| Integrante | Nº USP |
|---|---|
| Luís Carlos Delgado Torrecilha | 15472530 |
| Beatriz Fonseca Silva | 15653959 |
| [Nome 3] | [nº] |
| [Nome 4] | [nº] |

---

## 1. Descrição do produto

- **Nome e modelo:** Sonoff BASICR2 (modelo BASICR2/RFR2), fabricado pela SONOFF / ITEAD Technology Co., Ltd. É uma geração anterior aos modelos BASICR3 e BASICR4.
- **Funções principais:** liga e desliga uma carga em corrente alternada (100–240 V, 50/60 Hz, até 10 A / 2200 W) de forma remota via Wi-Fi, pelo aplicativo eWeLink. Também aceita acionamento manual por botão, agendamento, cenas, controle por assistentes de voz (Alexa, Google Assistant) e IFTTT [1][2].
- **Aplicações típicas:** automação residencial e predial, como iluminação, ventiladores, bombas e pequenos eletrodomésticos.
- **Segmento de mercado:** consumo (smart home / IoT), com forte presença no público maker/DIY por aceitar firmware alternativo.
- **Fotos/ilustrações:** [inserir foto externa do produto e foto da placa aberta]

## 2. Características técnicas

### 2.1 Unidade de processamento
- **Tipo e plataforma:** SoC Wi-Fi com microcontrolador integrado, em placa dedicada (não é SBC nem CoM).
- **Fabricante:** Espressif Systems.
- **Chip:** a revisão atual do Basic/BASICR2 usa o **ESP8285** (confirmado pela documentação da comunidade Tasmota, que registra a troca de layout da placa em 2018, e pelos perfis do ESPHome, que usam `board: esp8285`) [3][6][7]. Revisões mais antigas do Sonoff Basic usavam o ESP8266.
- **Arquitetura:** núcleo Tensilica L106 de 32 bits (série Diamond), com clock de 80 MHz (padrão) ou 160 MHz [3][4].

### 2.2 Memória
- **Flash:** o ESP8285 tem flash SPI integrada ao encapsulamento, com 1 MB nas versões N08/H08 e 2 MB na H16 [3].
- **RAM:** SRAM interna do SoC, com cerca de 80 KiB de dados de usuário nos chips da família ESP8266 [4].
- **EEPROM:** não há EEPROM dedicada. A configuração fica em setores da flash.

### 2.3 Sistema operacional
- O firmware de fábrica é proprietário e integrado à nuvem eWeLink. A Espressif disponibiliza para esse chip o ESP8266 NonOS SDK (sem SO, baseado em eventos) e o ESP8266 RTOS SDK (baseado em FreeRTOS) [5].
- Classificação: não é GPOS. O SDK usado pelo firmware de fábrica não é público, então o produto é *bare metal* ou RTOS.

### 2.4 Interfaces de comunicação com fio
- O chip oferece UART, SPI/HSPI, I2C (por software), I2S e SDIO [3][4].
- No produto, a interface exposta na placa é a **UART**: quatro pinos (3V3, RX, TX, GND) ao lado do botão, usados para gravar firmware [6].

### 2.5 Interfaces de comunicação sem fio
- **Wi-Fi IEEE 802.11 b/g/n, 2,4 GHz**, com modos STA, AP e STA+AP [1][3]. O modo AP é usado no pareamento em "modo compatível" (a rede ITEAD-xxxx é criada pelo próprio aparelho).
- Não possui Bluetooth, Zigbee nem LoRa. O RFR2 acrescenta RF de 433,92 MHz, mas o BASICR2 **não** suporta esse recurso [1][2].
- Suporta também controle local pela rede (LAN), segundo o material do produto.

### 2.6 Entradas e saídas (I/O)
Mapa de GPIOs da placa (Sonoff Basic / BASICR2) [6][7]:

| GPIO | Função |
|---|---|
| GPIO0 | Botão (acionamento manual e pareamento) |
| GPIO12 | Relé |
| GPIO13 | LED indicador |
| GPIO1 / GPIO3 | TX / RX (UART, acessíveis nos pinos de programação) |
| GPIO2 | Livre, acessível em algumas revisões |

O chip possui ADC e PWM, mas o produto não os utiliza.

### 2.7 Sensores e atuadores

| Elemento | Tipo | Interface com o SoC |
|---|---|---|
| Botão de pareamento / manual | Sensor digital (push-button) | GPIO0 com pull-up (nível baixo quando pressionado) [7] |
| LED indicador de Wi-Fi/estado | Atuador (indicação) | GPIO13 (ativo em nível baixo) [7] |
| LED vermelho de liga/desliga | Indicação do estado do relé, ligado ao circuito do relé | GPIO12 (junto ao relé) [7] |
| Relé eletromecânico (10 A) | Atuador de potência, comando digital | GPIO12 [6][7] |

Não há sensores analógicos (temperatura, corrente etc.). O modelo TH10/TH16 da mesma linha acrescenta sensor de temperatura e umidade [8].

### 2.8 Fonte de energia e alimentação
- Alimentação direta pela rede, de 100 a 240 V AC, 50/60 Hz [1].
- O SoC opera em 3,3 V, disponível no pino 3V3 da placa [6][3], o que indica que há uma fonte interna AC-DC para essa tensão.
- Não possui bateria nem backup. O comportamento do relé após queda de energia é configurável pelo aplicativo.

### 2.9 Firmware e atualizações
- Firmware de fábrica atualizado pelo aplicativo eWeLink, sem cabo.
- A Espressif documenta o mecanismo **FOTA (Firmware Over-The-Air)** para o ESP8266, com duas imagens (user1.bin e user2.bin) alternadas a cada atualização [5]. O esquema exato usado pela Sonoff não é público.
- É possível gravar firmware alternativo (Tasmota, ESPHome) pela UART. O ESPHome também permite OTA [6][7].

### 2.10 Segurança e proteção
- O chip suporta WPA/WPA2 com criptografia TKIP/AES [3]. Suporta TLS por software, com limitações de memória e desempenho.
- A carcaça é de policarbonato PC V0 (retardante de chama) e o produto declara certificações CE, FCC e RoHS [1][2].
- A comunicação com o aplicativo passa pela nuvem do fabricante (eWeLink).

### 2.11 Armazenamento externo
- Não possui. Só existe a flash interna do SoC.

### 2.12 Interface com o usuário
- Um botão (pareamento e acionamento manual) e LEDs de estado.
- A interface principal é o aplicativo eWeLink (Android e iOS), além de comandos de voz.

## 3. Validação científica

### 3.1 Artigo sobre a tecnologia central (Wi-Fi/ESP8266)

- **Base:** IEEE Xplore. **Termos de busca:** `ALL=(ESP8266) AND ALL=(WiFi) AND ALL=(Internet of Things)`
- **Referência:** J. Mesquita, D. Guimarães, C. Pereira, F. Santos and L. Almeida, "Assessing the ESP8266 WiFi module for the Internet of Things," in *Proc. 23rd IEEE Int. Conf. Emerging Technologies and Factory Automation (ETFA)*, Turin, Italy, 2018, pp. 784–791, doi: 10.1109/ETFA.2018.8502562.

**Resumo.** O artigo caracteriza o módulo ESP8266, um dispositivo Wi-Fi de baixo custo anunciado como de baixo consumo, cujo desempenho em aplicações de IoT ainda não estava documentado. Os autores motivam o trabalho com a conectividade de máquinas e produtos na Indústria 4.0, em que o Wi-Fi permite aproveitar a infraestrutura existente, mas consome muita energia. Eles exploram os modos de sleep do módulo e medem como o intervalo de beacon e o período DTIM afetam o consumo. Também medem a taxa de entrega de pacotes e a intensidade do sinal recebido em função da distância e da orientação da antena. Concluem que o módulo é adequado a aplicações alimentadas por bateria, com recargas a cada 2–4 dias em uma bateria de 1000 mAh e transmissões a cada poucos segundos.

**Análise crítica.**
- **Questão de pesquisa:** qual é o desempenho real do ESP8266 (consumo, alcance e confiabilidade) e ele serve para dispositivos IoT alimentados por bateria?
- **Importância:** o Wi-Fi é a tecnologia mais comum para acesso à internet, mas gasta muita energia, o que limita a autonomia dos dispositivos finais. Sem medições, o projetista não consegue dimensionar bateria nem escolher parâmetros da rede.
- **Limitações e pergunta aos autores:** o estudo se baseia em um módulo e em um conjunto de ensaios específicos, e os valores dependem da infraestrutura usada (ponto de acesso, beacon, DTIM). [O grupo deve conferir na seção de conclusão quais limitações os próprios autores citam.] Pergunta sugerida: como o consumo mudaria com segurança ativa (TLS/MQTT sobre TLS) e em ambientes com muita interferência de outras redes Wi-Fi?
- **Relação com o Sonoff:** o BASICR2 é alimentado pela rede elétrica, então o consumo é menos crítico. O artigo valida, porém, o uso do ESP8266/ESP8285 (WPA/WPA2, pilha TCP/IP completa) e mostra como alcance e orientação da antena afetam a conectividade.

### 3.2 Artigo de aplicação (estudo de caso)

- **Base:** IEEE Xplore. **Termos de busca:** `ALL=(ESP8266) AND ALL=(relay) AND ALL=(home automation)`
- **Referência:** R. T. Yunardi, A. A. Firdaus, M. N. Abdulloh, S. D. N. Nahdliyah and K. T. Putra, "Relay Module IoT Devices for Remote Controlling of Home Automation System," in *Proc. 2nd Int. Conf. Electronic and Electrical Engineering and Intelligent System (ICE3IS)*, Yogyakarta, Indonesia, 2022, doi: 10.1109/ICE3IS56585.2022.10010040.

**Resumo.** O trabalho propõe o controle remoto de eletrodomésticos de uma casa por meio da Internet das Coisas. Os autores usam relés de comando para ligar e desligar tensões de 220 V AC. Um microcontrolador ESP8266 com módulo de relés recebe, pela rede Wi-Fi, comandos enviados de um smartphone e aciona os eletrodomésticos remotamente. A arquitetura é a mesma do Sonoff BASICR2: SoC Wi-Fi, relé de potência e aplicativo móvel.

**Análise crítica.**
- **Questão de pesquisa:** como projetar um sistema barato de comando remoto de cargas de 220 V com ESP8266, relés e smartphone?
- **Importância:** a automação residencial exige acionamento remoto seguro e acessível de cargas de potência, e o ESP8266 reduz o custo de integrar conectividade a equipamentos comuns.
- **Limitações e pergunta aos autores:** [o grupo deve ler o artigo para registrar as limitações que os autores declaram]. Perguntas sugeridas: como foram tratados o isolamento elétrico e a segurança na comutação de 220 V? Há autenticação e criptografia nos comandos? Qual a latência medida entre o comando no smartphone e o acionamento do relé?
- **Relação com o Sonoff:** o artigo descreve um protótipo acadêmico da mesma classe de produto, enquanto o BASICR2 é a versão comercial, com carcaça certificada, fonte integrada e nuvem do fabricante.

> Nota: o resumo e a análise acima foram escritos a partir dos resumos (abstracts) publicados. A IEEE Xplore exige acesso institucional; recomenda-se ler os artigos completos pela VPN da USP e ajustar o texto, principalmente os trechos entre colchetes.

## 4. Referências

[1] SONOFF, *BASIC R2 User Manual*. Disponível em: https://cdn.shopify.com/s/files/1/0252/6615/9704/files/BASIC-R2_User_Manual.pdf

[2] SONOFF, "RFR2", documentação oficial. Disponível em: https://help.sonoff.tech/docs/rfr2

[3] Espressif Systems, *ESP8285 Datasheet*, v2.6, 2023. Disponível em: https://www.espressif.com/sites/default/files/documentation/0a-esp8285_datasheet_en.pdf

[4] Espressif Systems, *ESP8266EX Datasheet*. Disponível em: https://documentation.espressif.com/0a-esp8266ex_datasheet_en.html

[5] Espressif Systems, "ESP8266 – Resources (SDKs, FOTA, low-power guides)". Disponível em: https://www.espressif.com/en/products/modules/esp8266/resources

[6] Tasmota, "Sonoff Basic" (wiki do projeto). Disponível em: https://github.com/FengtianGu/Sonoff-Tasmota/wiki/Sonoff-Basic

[7] ESPHome Devices, "Sonoff BASIC R2 v1.4". Disponível em: https://devices.esphome.io/devices/sonoff-basic-r2-v14/

[8] SONOFF, "Smart switches – especificações da linha (BASICR2, BASICR3, TH10/TH16 etc.)". Disponível em: https://static.chipdip.ru/lib/936/DOC044936423.pdf

[9] J. Mesquita et al., "Assessing the ESP8266 WiFi module for the Internet of Things," ETFA 2018, pp. 784–791, doi: 10.1109/ETFA.2018.8502562.

[10] R. T. Yunardi et al., "Relay Module IoT Devices for Remote Controlling of Home Automation System," ICE3IS 2022, doi: 10.1109/ICE3IS56585.2022.10010040.
