# Coleira inteligente para cães

Protótipo de coleira que reúne sensores de movimento, temperatura, som e pulso em uma placa de 44 × 41 mm com ESP32-C3. O projeto começou na UFOP e foi apresentado no Encontro de Saberes de 2024. A placa apresentada aqui é a versão 7, de dezembro de 2026. Este repositório apresenta o projeto; o código e os arquivos do KiCad não são públicos.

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

- Duas camadas, feita para fabricação em fresa, com trilhas de pelo menos 0,6 mm.
- Área sem cobre sob a antena do ESP32.
- Um diodo 1N5817 separa a bateria do USB, e os dois podem ficar ligados juntos.
- Divisor de tensão para ler a carga da bateria.
- 14 jumpers de fio, porque os furos da fresa não são metalizados.

Os detalhes estão em [docs/circuito-v7.md](docs/circuito-v7.md).

## Firmware

O firmware de bancada, em C++, lê os sensores uma vez por segundo, grava um CSV no cartão e registra áudio WAV em uma tarefa separada, a 16 kHz. Ele ainda não foi adaptado para os pinos da placa v7.

## Verificação

- Os três ambientes do firmware compilam com o PlatformIO.
- O esquemático passa no ERC com 0 erros e 7 avisos.
- No DRC, a placa não tem ligações abertas nem curtos. Há 1 erro conhecido, de alívio térmico no pino de GND do conector do DS18B20 (J7), além de avisos, principalmente de serigrafia e de biblioteca.

## Limitações

- Em simulação, a tensão de 3,3 V cai abaixo de 3,0 V nos picos do Wi-Fi quando a bateria está em 40% ou menos. O ESP32 pode reiniciar nessa condição.
- As leituras de BPM e SpO2 são experimentais. O protótipo não serve para diagnóstico veterinário.
