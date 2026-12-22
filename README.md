# Coleira inteligente para cães

Uma placa de 44 × 41 mm com ESP32-C3 que mede movimento, temperatura, som e pulso de um cachorro. O projeto começou na UFOP e foi apresentado no Encontro de Saberes de 2024. A placa da imagem é a versão 7, de dezembro de 2026.

O código e os arquivos do KiCad não estão publicados.

*Smart dog collar prototype: a 44 × 41 mm ESP32-C3 board with motion, temperature, sound and pulse sensors.*

![Placa em 3D](imagens/placa-3d.png)

## Sensores

| Módulo | O que mede |
|---|---|
| MPU6050 | Aceleração e rotação |
| MAX30102 | Sinal óptico de pulso |
| DS18B20 | Temperatura |
| INMP441 | Som |
| microSD | Armazena as leituras e o áudio |

## Placa

A placa foi desenhada para sair de uma fresa, e isso mandou no projeto. As trilhas têm pelo menos 0,6 mm. Como os furos não são metalizados, 14 jumpers de fio completam as ligações.

Um diodo 1N5817 separa a bateria do USB, então os dois podem ficar ligados ao mesmo tempo. A área embaixo da antena do ESP32 ficou sem cobre.

O resto está em [docs/circuito-v7.md](docs/circuito-v7.md).

## Firmware

O firmware é em C++. Ele lê os sensores uma vez por segundo e grava um CSV no cartão. O áudio roda em outra tarefa, em WAV a 16 kHz. Por enquanto ele usa os pinos da montagem de bancada e falta adaptar para a v7.

## Verificação

- Os três ambientes do firmware compilam com o PlatformIO.
- O esquemático passa no ERC com 0 erros e 7 avisos.
- No DRC, a placa não tem ligações abertas nem curtos. Há 1 erro conhecido, de alívio térmico no pino de GND do conector do DS18B20 (J7), além de avisos, principalmente de serigrafia e de biblioteca.

## O que ainda falta resolver

- Em simulação, a tensão de 3,3 V cai abaixo de 3,0 V nos picos do Wi-Fi quando a bateria está em 40% ou menos. O ESP32 pode reiniciar nessa condição.
- As leituras de BPM e SpO2 são experimentais. O protótipo não serve para diagnóstico veterinário.
