# Circuito da coleira, versão 7 (15/12/2026)

## Situação na data

| Verificação | Resultado |
|---|---|
| ERC (esquemático) | 0 erros (7 avisos antigos) |
| DRC: ligações abertas | 0 |
| DRC: curtos / clearance | 0 |
| Esquemático × PCB | batem (só diferenças de campo, cosméticas) |
| Trilhas no lado do módulo (não soldável) | 0 |

## Alimentação

Bateria → TP4056 (fora da placa) → chave KCD-002 (fora da placa) → furos **J1**
(VBAT, GND) → **D1 1N5817** → pino 5V da ESP32-C3 SuperMini → regulador → 3V3.

- D1 isola a bateria do USB da ESP: os dois podem ficar ligados juntos.
- Divisor R1/R2 470 k + C1 100 nF → VBAT_ADC (≈4,5 µA).
- Trilhas de 0,6 mm em tudo, inclusive alimentação (pico ≈350 mA; 0,6 mm aguenta ≈1,6 A).

## Placa

- 44 × 41 mm, retângulo com cantos de raio 5 mm, 2 camadas, plano GND nas duas faces.
- Feita para fresa: trilha mínima 0,6 mm, isolação 0,4 mm, furos não metalizados.
- Sem cobre sob a antena da ESP (zona proibida `ANTENA_ESP32_SEM_COBRE`).
- 3 furos M2 (H1, H2, H3).

| Ref | Peça | Face | Como liga |
|---|---|---|---|
| U1 | ESP32-C3 SuperMini | frente | soldada por baixo |
| J5 | MPU6050 (GY-521) | frente | soldado por baixo |
| J6 | INMP441 | frente | soldado por baixo |
| J8 | Módulo microSD | verso | soldado por cima |
| D1, C1 | 1N5817, 100 nF | frente | — |
| R1–R5 | resistores axiais | verso | — |
| J4 | MAX30102 (7 fios) | furos | fio |
| J7 | DS18B20 (3 fios) | furos | fio |
| J1 | entrada de energia (2 fios) | furos | fio |

## Autonomia estimada

| Uso | ~800 mAh (603443) | 2000 mAh (SR674361P) |
|---|---|---|
| Wi-Fi sempre ativo | 6–9 h | 15–24 h |
| Wi-Fi em lotes a cada 10 min | 10–14 h | 25–35 h |
| Modo econômico (sleep) | ~2,5 dias | ~6 dias |

Pendente: confirmar qual bateria vai na coleira.
