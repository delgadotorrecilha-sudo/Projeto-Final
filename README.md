# SEL0337 – Projeto Final | Parte 1: Caracterização de Sistema Embarcado

**Produto:** Sonoff BASICR2 (interruptor inteligente Wi-Fi)

| Integrante | Nº USP |
|---|---|
| Luís Carlos Delgado Torrecilha | 15472530 |
| Beatriz Fonseca Silva | 15653959 |
| Lucas Manoel Freitas da Silva | 15471884 |
| Gabriel Suerdieck Nardelli | 15453960 |

---

## 1. Descrição do produto

O **Sonoff BASICR2** (modelo comercial BASICR2/RFR2) é um interruptor inteligente Wi-Fi fabricado pela SONOFF / ITEAD Technology Co., Ltd., pertencente à geração anterior aos modelos BASICR3 e BASICR4 [1][2]. O dispositivo atua no seccionamento remoto de cargas em corrente alternada (100–240 V, 50/60 Hz, até 10 A ou 2200 W) por meio de conexão Wi-Fi integrada ao aplicativo eWeLink, além de oferecer acionamento físico por botão, rotinas de agendamento, cenas e integração com assistentes de voz (Alexa, Google Assistant) e IFTTT [1][2].

Voltado ao mercado de consumo (*smart home* e IoT), o produto é amplamente empregado em automação residencial e predial — controlando iluminação, ventiladores, bombas e pequenos eletrodomésticos — e ganhou forte adoção na comunidade *maker* pela facilidade de gravação de firmwares abertos.

![Placa](https://github.com/delgadotorrecilha-sudo/Projeto-Final/blob/main/Placa.jpg)

![Modelo](https://github.com/delgadotorrecilha-sudo/Projeto-Final/blob/main/Modelo.jpg)
---

## 2. Características técnicas

### 2.1 Unidade de processamento
O sistema baseia-se em uma placa dedicada equipada com um SoC Wi-Fi de microcontrolador integrado (não configurando um SBC nem um CoM). Nas revisões atuais do BASICR2, a fabricante utiliza o chip **ESP8285** da Espressif Systems — conforme documentado pelos perfis de hardware dos projetos Tasmota e ESPHome após a revisão de layout ocorrida em 2018 —, substituindo o ESP8266 presente nas primeiras versões do Sonoff Basic [3][6][7]. O núcleo de processamento é um **Tensilica L106** de 32 bits (série Diamond), operando com clock padrão de 80 MHz e suporte a até 160 MHz [3][4].

### 2.2 Memória
* **Flash:** O ESP8285 conta com memória flash SPI integrada diretamente ao encapsulamento do chip, com capacidade de 1 MB nas variantes N08/H08 ou 2 MB na variante H16 [3].
* **RAM:** Dispõe de SRAM interna no SoC, oferecendo cerca de 80 KiB disponíveis para dados de usuário na arquitetura da família ESP8266 [4].
* **EEPROM:** Não há memória EEPROM dedicada; os parâmetros de configuração e estado são armazenados em setores específicos da própria flash.

### 2.3 Sistema operacional
O produto sai de fábrica com um firmware proprietário integrado à infraestrutura em nuvem da eWeLink. Para desenvolvimento nessa família de chips, a Espressif disponibiliza oficialmente o *ESP8266 NonOS SDK* (orientado a eventos, sem sistema operacional) e o *ESP8266 RTOS SDK* (baseado em FreeRTOS) [5]. Como o código-fonte do firmware original não é aberto, o sistema enquadra-se na categoria de firmware embarcado dedicado (*bare metal* ou RTOS), não utilizando um sistema operacional de propósito geral (GPOS).

### 2.4 Interfaces de comunicação com fio
Embora o SoC suporte internamente barramentos UART, SPI/HSPI, I2C (implementado via software), I2S e SDIO [3][4], a única interface física exposta na placa do Sonoff BASICR2 é a **UART**, disponibilizada por meio de um barramento de quatro pinos (`3V3`, `RX`, `TX` e `GND`) posicionado ao lado do botão tátil para depuração e gravação de firmware [6].

### 2.5 Interfaces de comunicação sem fio
A conectividade sem fio ocorre via **Wi-Fi IEEE 802.11 b/g/n na faixa de 2,4 GHz**, com suporte aos modos *Station* (STA), *Access Point* (AP) e híbrido (STA+AP) [1][3]. Durante o pareamento inicial em modo de compatibilidade, o módulo opera como AP criando uma rede própria (`ITEAD-xxxx`) para receber as credenciais da rede local. O BASICR2 também suporta controle direto em rede local (LAN) sem depender exclusivamente da nuvem, mas não possui suporte a Bluetooth, Zigbee, LoRa ou radiofrequência de 433,92 MHz (recurso restrito à variante RFR2) [1][2].

### 2.6 Entradas e saídas (I/O)
Apesar de o silício contar com conversor analógico-digital (ADC) e saídas PWM, esses periféricos não são aproveitados no circuito do BASICR2. O mapeamento dos pinos de propósito geral (GPIOs) utilizados na placa segue a distribuição abaixo [6][7]:

| GPIO | Função no circuito |
|---|---|
| `GPIO0` | Leitura do botão físico (acionamento manual e entrada em modo de pareamento) |
| `GPIO12` | Acionamento do relé eletromecânico e do LED vermelho indicador de carga |
| `GPIO13` | Controle do LED indicador de status e conexão Wi-Fi |
| `GPIO1` / `GPIO3` | Pinos `TX` e `RX` da interface UART (acessíveis no header de programação) |
| `GPIO2` | Pino livre (acessível em pontos de teste de algumas revisões da placa) |

### 2.7 Sensores e atuadores
O dispositivo não incorpora sensores analógicos ambientais ou de medição elétrica (como temperatura, tensão ou corrente), diferencial presente apenas nos modelos TH10/TH16 da mesma família [8]. Os elementos de entrada e saída limitam-se a interfaces digitais discretas:

| Elemento | Tipo | Interface com o SoC |
|---|---|---|
| Botão tátil | Entrada digital (*push-button*) | `GPIO0` com resistor de *pull-up* (ativo em nível lógico baixo) [7] |
| LED de status Wi-Fi | Atuador óptico (sinalização) | `GPIO13` (ativo em nível lógico baixo) [7] |
| LED indicador de carga | Atuador óptico (sinalização) | `GPIO12` (acionado em paralelo ao circuito do relé) [7] |
| Relé eletromecânico (10 A) | Atuador de potência | `GPIO12` (comando digital via estágio transistorizado) [6][7] |

### 2.8 Fonte de energia e alimentação
O módulo é alimentado diretamente pela rede elétrica alternada entre 100 V e 240 V AC (50/60 Hz) [1]. Internamente, a placa integra uma fonte chaveada AC-DC isolada que fornece 3,3 V DC regulados para o SoC (tensão acessível no pino `3V3` do header serial) e alimentação para a bobina do relé [3][6]. Não há bateria interna ou circuito de *backup*; em caso de queda de energia, o estado de retorno do relé (ligado, desligado ou último estado) é mantido na flash e gerenciado conforme configuração do usuário no aplicativo.

### 2.9 Firmware e atualizações
As atualizações do firmware original são realizadas remotamente via aplicativo eWeLink sem necessidade de conexão física. A arquitetura da Espressif implementa o mecanismo **FOTA (*Firmware Over-The-Air*)** particionando a flash para alternar entre duas imagens de aplicação (`user1.bin` e `user2.bin`) a cada atualização [5], embora os detalhes de empacotamento proprietário da SONOFF não sejam públicos. Pela interface UART exposta, é possível substituir o firmware original por alternativas de código aberto como Tasmota ou ESPHome, que também habilitam atualizações OTA locais [6][7].

### 2.10 Segurança e proteção
No âmbito de rede, o chip oferece suporte nativo aos protocolos de autenticação WPA/WPA2 com criptografia TKIP/AES [3], além de suportar conexões seguras via TLS por software (sujeitas às restrições de memória SRAM e processamento do L106). Toda a comunicação remota com o aplicativo transita pelos servidores em nuvem da fabricante. Fisicamente, o invólucro é moldado em policarbonato retardante de chamas classe PC V0, possuindo certificações regulatórias CE, FCC e RoHS [1][2].

### 2.11 Armazenamento externo
O projeto não dispõe de interfaces ou slots para armazenamento externo, restringindo-se à memória flash interna do ESP8285.

### 2.12 Interface com o usuário
A interação física local resume-se a um único botão multifunção (acionamento imediato da carga e pareamento) e aos LEDs indicadores de rede e estado do relé. A configuração avançada, criação de rotinas e controle remoto são realizados integralmente pelo aplicativo móvel eWeLink (Android e iOS) ou por integrações de voz.

---

## 3. Validação científica

### 3.1 Artigo sobre a tecnologia central (Wi-Fi / ESP8266)

* **Base de dados:** IEEE Xplore
* **String de busca:** `ALL=(ESP8266) AND ALL=(WiFi) AND ALL=(Internet of Things)`
* **Referência:** J. Mesquita, D. Guimarães, C. Pereira, F. Santos and L. Almeida, "Assessing the ESP8266 WiFi module for the Internet of Things," in *Proc. 23rd IEEE Int. Conf. Emerging Technologies and Factory Automation (ETFA)*, Turin, Italy, 2018, pp. 784–791, doi: 10.1109/ETFA.2018.8502562 [9].

**Resumo**
O trabalho caracteriza experimentalmente o módulo Wi-Fi ESP8266 voltado a aplicações de Internet das Coisas e Indústria 4.0, avaliando o compromisso entre baixo custo, integração direta com redes IEEE 802.11 existentes e eficiência energética. Os autores analisam os três modos de economia de energia nativos do chip (*Modem-sleep*, *Light-sleep* e *Deep-sleep*), medindo o consumo de corrente sob diferentes configurações de *beacon interval* e período DTIM do ponto de acesso, além de avaliar o alcance interno, a taxa de entrega de pacotes (PDR) e a latência de ida e volta (RTD) em função da distância e da orientação da antena integrada na placa. Os ensaios demonstram que, para transmissões periódicas na escala de segundos, o módulo alcança autonomia de 2 a 4 dias em uma bateria de 1000 mAh, mantendo taxas de entrega superiores a 99% em ambientes internos no mesmo pavimento.

**Análise crítica**
* **Questão de pesquisa:** Qual é o desempenho real do módulo ESP8266 em termos de consumo energético, alcance e confiabilidade de comunicação em ambientes internos, e ele é viável para dispositivos IoT alimentados por bateria?
* **Importância:** Embora o Wi-Fi dispense gateways proprietários ao aproveitar a infraestrutura de rede já instalada, seu consumo energético costuma restringir o uso em nós sensores autônomos. Quantificar empiricamente os modos de suspensão e o impacto dos parâmetros do roteador permite dimensionar baterias e ajustar a rede com precisão.
* **Limitações e perguntas aos autores:** Na seção de conclusão, os próprios autores apontam como limitação o fato de os testes terem sido restritos a um ponto de acesso estático em modo de infraestrutura tradicional, indicando como trabalhos futuros a avaliação do desempenho durante processos de *handover* entre múltiplos pontos de acesso e a análise em modos *Wi-Fi Direct*, *softAP* e operação combinada *station/softAP* (necessários em aplicações de controle sem infraestrutura fixa). Além disso, os ensaios de consumo não contemplaram o impacto computacional de camadas de segurança ativa (como TLS sobre MQTT) nem cenários de alta interferência eletromagnética industrial. Pergunta pertinente aos autores: *Como o consumo médio no modo Light-sleep e o tempo de reconexão no Deep-sleep se comportam quando o tráfego exige autenticação mútua via TLS em redes congestionadas?*
* **Relação com o Sonoff BASICR2:** Como o BASICR2 é alimentado continuamente pela rede elétrica AC, as restrições de bateria exploradas no artigo não são críticas para sua operação. Contudo, o estudo valida tecnicamente a arquitetura do núcleo ESP8266/ESP8285 presente no produto, comprovando a estabilidade de sua pilha TCP/IP nativa, a robustez da antena impressa em ambientes internos com obstáculos de alvenaria e o comportamento do modo *softAP* utilizado pelo Sonoff durante a etapa de pareamento.

---

### 3.2 Artigo de aplicação (estudo de caso)

* **Base de dados:** IEEE Xplore
* **String de busca:** `ALL=(ESP8266) AND ALL=(relay) AND ALL=(home automation)`
* **Referência:** R. T. Yunardi, A. A. Firdaus, M. N. Abdulloh, S. D. N. Nahdliyah and K. T. Putra, "Relay Module IoT Devices for Remote Controlling of Home Automation System," in *Proc. 2nd Int. Conf. Electronic and Electrical Engineering and Intelligent System (ICE3IS)*, Yogyakarta, Indonesia, 2022, doi: 10.1109/ICE3IS56585.2022.10010040 [10].

**Resumo**
O artigo apresenta o desenvolvimento e a validação experimental de um protótipo de automação residencial para acionamento remoto de cargas elétricas em 220 V AC via Internet. A arquitetura utiliza uma placa de desenvolvimento baseada no microcontrolador ESP8266 (WeMos D1) conectada a um módulo de relés optoacoplados de 8 canais (5 V DC) e integrada ao aplicativo móvel Blynk por meio de comunicação Wi-Fi TCP/IP. Os autores avaliam o sistema em três etapas: o tempo de resposta entre o comando no smartphone e o microcontrolador (obtendo médias entre 0,141 s e 0,159 s em testes locais de 1 m a 10 m, mantendo desempenho equivalente em testes intermunicipais a até 752 km de distância), o chaveamento lógico dos relés e o acionamento efetivo das cargas finais.

**Análise crítica**
* **Questão de pesquisa:** Como implementar um sistema de baixo custo, confiável e com baixo tempo de resposta para o controle remoto de eletrodomésticos em 220 V AC utilizando o microcontrolador ESP8266, módulos de relé e uma interface móvel via Internet?
* **Importância:** A integração de cargas residenciais convencionais à Internet das Coisas exige interfaces de potência seguras e de baixo custo que permitam o seccionamento remoto sem exigir a substituição dos eletrodomésticos existentes.
* **Limitações e perguntas aos autores:** Na conclusão do trabalho, os autores reconhecem como limitação a simplicidade funcional do protótipo atual, destacando a necessidade de expandir os recursos embarcados no módulo de relés e tornar a interface do aplicativo mais interativa para suportar tomadas de decisão voltadas à segurança elétrica e eficiência energética. Do ponto de vista de engenharia, observa-se também que o estudo não apresenta medições quantitativas da latência nos testes de longa distância (limitando-se a afirmar que não houve diferença perceptível em relação ao laboratório), não avalia o comportamento do sistema em caso de perda de conectividade com o servidor nuvem e não detalha requisitos de isolação galvânica e proteção térmica na montagem. Perguntas pertinentes aos autores: *Qual mecanismo de segurança ou fallback local foi implementado caso a conexão com o servidor Blynk seja interrompida durante o acionamento de uma carga, e houve avaliação de isolação e suportabilidade térmica nas trilhas de 220 V para operação contínua?*
* **Relação com o Sonoff BASICR2:** O estudo de caso reproduz em nível de bancada acadêmica exatamente a mesma topologia funcional do Sonoff BASICR2: um SoC da família ESP8266 conectado via Wi-Fi a uma plataforma em nuvem que recebe comandos de um smartphone e aciona um relé eletromecânico para comutar cargas de rede elétrica. A comparação evidencia o salto de engenharia do produto comercial, que integra a fonte AC-DC, o circuito de comando do relé, o botão físico e o microcontrolador em uma única placa compacta encerrada em carcaça certificada.

---

## 4. Referências

[1] SONOFF, *BASIC R2 User Manual*. Disponível em: https://sonoff.tech/product-document/diy-smart-switches-doc/basicr2-doc/

[2] SONOFF, *RFR2 – Official Documentation*. Disponível em: https://help.sonoff.tech/docs/rfr2

[3] Espressif Systems, *ESP8285 Datasheet*, v2.6, 2023. Disponível em: https://www.espressif.com/sites/default/files/documentation/0a-esp8285_datasheet_en.pdf

[4] Espressif Systems, *ESP8266EX Datasheet*. Disponível em: https://documentation.espressif.com/0a-esp8266ex_datasheet_en.html

[5] Espressif Systems, *ESP8266 – Resources (SDKs, FOTA, low-power guides)*. Disponível em: https://www.espressif.com/en/products/modules/esp8266/resources

[6] Tasmota Documentation, *Sonoff Basic / BASICR2*. Disponível em: https://tasmota.github.io/docs/devices/Sonoff-Basic/

[7] ESPHome Devices, *Sonoff BASIC R2 v1.4*. Disponível em: https://devices.esphome.io/devices/sonoff-basic-r2-v14/

[8] SONOFF, *DIY Smart Switches – Product Line Comparison*. Disponível em: https://sonoff.tech/products/diy-smart-switches/

[9] J. Mesquita, D. Guimarães, C. Pereira, F. Santos and L. Almeida, "Assessing the ESP8266 WiFi module for the Internet of Things," in *Proc. 23rd IEEE Int. Conf. Emerging Technologies and Factory Automation (ETFA)*, Turin, Italy, 2018, pp. 784–791, doi: 10.1109/ETFA.2018.8502562.

[10] R. T. Yunardi, A. A. Firdaus, M. N. Abdulloh, S. D. N. Nahdliyah and K. T. Putra, "Relay Module IoT Devices for Remote Controlling of Home Automation System," in *Proc. 2nd Int. Conf. Electronic and Electrical Engineering and Intelligent System (ICE3IS)*, Yogyakarta, Indonesia, 2022, pp. 350–354, doi: 10.1109/ICE3IS56585.2022.10010040.
