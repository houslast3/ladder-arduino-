# Arduino Logic — Ladder e SCADA

Editor Ladder e painel SCADA no navegador, com firmware intérprete para Arduino Uno. O editor cria lógica Ladder, mostra o comando serial correspondente e comunica com o intérprete que está no repositório.

## Recursos

- Editor de rungs com contatos NO/NC, ramificações paralelas, temporizadores, contadores, comparações, operações matemáticas, PWM, variáveis virtuais e exibição em LCD.
- Painel SCADA configurável, catálogo de portas/variáveis e armazenamento dos layouts no navegador.
- Web Serial envia o programa e consulta estado a 9600 baud.
- Firmware intérprete executa comandos `CODE:`/`STATUS`, persiste o código em EEPROM e controla entradas e saídas.

## Hardware e dependências

- Arduino Uno; o firmware usa D1–D6 como entradas digitais, D7 para DHT22, D8 para DS18B20, A0/A1 como saídas digitais auxiliares, A2/A3 como entradas analógicas, D9/D10 como PWM e D11–D13 como saídas digitais.
- DHT22, DS18B20 e LCD 16×2 I²C são opcionais no código quando as bibliotecas correspondentes estão disponíveis: DHT, OneWire, DallasTemperature, Wire e LiquidCrystal_I2C.
- Navegador desktop Chromium (Chrome ou Edge) com Web Serial e Arduino conectado por USB.

## Como executar

1. Abra `arduino_logic_interpreter/arduino_logic_interpreter.ino` no Arduino IDE, selecione Arduino Uno e a porta correta; instale as bibliotecas dos sensores/display que pretende usar e grave o firmware. A serial opera a 9600 baud.
2. A partir da raiz do clone, inicie um servidor estático, por exemplo:

   ```powershell
   py -m http.server 8000
   ```

3. Abra `http://localhost:8000/`, conecte à porta serial no navegador e autorize o acesso. O painel também pode ser acessado diretamente em `http://localhost:8000/scada.html`.

O servidor HTTP é necessário para o uso de Web Serial em contexto seguro (`localhost`). Os pinos e sensores opcionais devem ser conferidos com a placa e os módulos reais.

## Arquivos

- [Editor `index.html`](https://github.com/houslast3/ladder-arduino-/blob/main/index.html), [`index.js`](https://github.com/houslast3/ladder-arduino-/blob/main/index.js) e [`port_catalog.js`](https://github.com/houslast3/ladder-arduino-/blob/main/port_catalog.js).
- [SCADA `scada.html`](https://github.com/houslast3/ladder-arduino-/blob/main/scada.html) e [`scada.js`](https://github.com/houslast3/ladder-arduino-/blob/main/scada.js).
- [Firmware intérprete](https://github.com/houslast3/ladder-arduino-/blob/main/arduino_logic_interpreter/arduino_logic_interpreter.ino).
- [Manual em PDF](https://github.com/houslast3/ladder-arduino-/blob/main/manual.pdf).

## Imagens

![Editor Ladder com rungs adicionados e o código gerado.](figuras/ui-01-editor-ladder.png)

Editor Ladder com rungs adicionados e o código gerado.

![Painel SCADA no estado inicial, antes de adicionar elementos.](figuras/captura-interface.png)

Painel SCADA no estado inicial, antes de adicionar elementos.

Capturas da interface local; nenhuma conexão serial com o Arduino foi iniciada.
