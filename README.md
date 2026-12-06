# Controlador de Estufa Inteligente com Arduino

Sistema embarcado para monitorar e controlar o microclima de estufas agrícolas ou domésticas. Um Arduino lê temperatura, umidade do ar e luminosidade, indica o estado da temperatura com um semáforo de LEDs, dispara um alarme sonoro em situação crítica e liga a iluminação artificial por meio de um relé quando o ambiente escurece.

Todo o código está em [`estufa.ino`](estufa.ino).

## Funcionalidades

- **Monitoramento ambiental:** leitura de temperatura e umidade do ar (sensor DHT11) e de luminosidade (LDR) a cada 2 segundos.
- **Controle de iluminação:** aciona automaticamente a lâmpada (via relé) quando a luminosidade cai abaixo do limite.
- **Semáforo de status da temperatura:**
  - **Verde:** temperatura ideal
  - **Amarelo:** atenção (temperatura subindo ou descendo)
  - **Vermelho:** perigo (temperatura crítica)
- **Alarme sonoro:** buzzer toca em caso de temperatura crítica.
- **Detecção de falha do sensor:** se a leitura do DHT11 falhar, o LED vermelho pisca e uma mensagem é enviada ao monitor serial.
- **Monitor serial:** exibe temperatura, umidade e luminosidade em tempo real.

## Hardware necessário

- 1x placa Arduino (Uno, Nano ou compatível)
- 1x sensor de temperatura e umidade **DHT11**
- 1x sensor de luminosidade (**LDR**) + resistor de 10 kΩ (divisor de tensão)
- 1x módulo relé de 1 canal (para a lâmpada ou fita LED)
- 3x LEDs (verde, amarelo e vermelho) + resistores de 220 Ω ou 330 Ω
- 1x buzzer (piezo)
- Protoboard e jumpers

## Pinagem

| Componente | Pino do Arduino | Observação |
| :--- | :--- | :--- |
| LED vermelho | D13 | Indicador de perigo e de falha do sensor |
| LED amarelo | D12 | Indicador de atenção |
| LED verde | D11 | Indicador de temperatura ideal |
| Buzzer | D10 | Alarme sonoro (`tone` de 1000 Hz por 250 ms) |
| Relé (luz) | D9 | Acionado em nível **LOW** (LOW liga, HIGH desliga) |
| DHT11 (dados) | A0 | Usado como pino digital pela biblioteca DHT |
| LDR | A2 | Leitura analógica (0 a 1023) |

## Lógica de controle

O `loop()` executa a cada 2 segundos, que é o intervalo mínimo de leitura do DHT11.

### 1. Temperatura (DHT11)

| Estado | Condição no código | Ação |
| --- | --- | --- |
| Atenção | `28 <= T <= 34` ou `5 <= T <= 10` | LED amarelo aceso, buzzer desligado |
| Crítico | `T > 35` ou `T < 5` | LED vermelho aceso + buzzer |
| Ideal | qualquer outro valor (na prática, de 11 °C a 27 °C) | LED verde aceso, buzzer desligado |

Ponto de atenção: como o estado ideal é o `else` das outras condições, valores que não entram em nenhuma faixa (por exemplo, exatamente 35 °C, ou valores fracionados como 34,5 °C) também acendem o LED verde. Ajustar os limites para faixas contínuas (`T >= 35`, `T > 34`, etc.) é uma melhoria simples.

### 2. Iluminação (LDR)

O limite fica na constante `LIMITE_LUZ` (padrão `400`), que pode ser ajustada conforme o LDR e o resistor usados.

| Leitura do LDR | Situação | Ação |
| --- | --- | --- |
| `< 400` | Ambiente escuro | Relé em LOW: liga a luz artificial |
| `>= 400` | Ambiente claro | Relé em HIGH: desliga a luz artificial |

Na inicialização, o relé começa desligado (HIGH) e o programa espera 2 segundos para o DHT11 estabilizar.

### 3. Falha de leitura

Se `readTemperature()` ou `readHumidity()` retornar `NaN`, o programa escreve "Falha ao ler o sensor DHT11! Verifique os cabos." no serial, pisca o LED vermelho por 500 ms e reinicia o ciclo sem atualizar os atuadores.

## Como rodar

1. Monte o circuito conforme a tabela de pinagem.
2. Na Arduino IDE, instale a biblioteca **DHT sensor library** (Adafruit) pelo Gerenciador de Bibliotecas, junto com a dependência **Adafruit Unified Sensor**, se solicitada.
3. Abra o `estufa.ino`, selecione a placa e a porta e faça o upload.
4. Abra o monitor serial em **9600 baud** para acompanhar as leituras no formato abaixo (valores ilustrativos):
   ```
   Temp: 24.00 °C | Umid Ar: 55.00 % | Luz: 612
   ```

## Como testar

- **Luz:** cubra o LDR com a mão para simular a noite. O relé deve estalar e acender a luz.
- **Temperatura (simulação):** para testar o alarme sem aquecer o ambiente, adicione temporariamente a linha `temperatura = 40;` logo após a leitura do sensor. O LED vermelho acende e o buzzer toca.
- **Falha do sensor:** desconecte o fio de dados do DHT11. O LED vermelho deve piscar e a mensagem de falha aparecer no serial.

## Tecnologias

- C++ (Arduino)
- Biblioteca DHT (`#include <DHT.h>`)
- Funções nativas do Arduino: `analogRead`, `digitalWrite`, `tone`/`noTone`, `Serial`

---

**Autor:** Jhonathan Henrique · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
