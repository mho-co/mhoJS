# mhoJS

> [!WARNING]
> **Repositório sem manutenção.** Os exemplos foram escritos para o software v1 dos equipamentos MHO Keeper 3 e ficam aqui só como referência histórica.
>
> **Não use os exemplos de controle em bombas, motores, válvulas ou outras cargas reais.** Alguns têm falhas conhecidas: podem ligar e desligar a saída sem parar, religar cargas sozinhos depois de uma queda de energia ou deixar uma carga ligada quando a comunicação cai.
>
> Para um projeto novo, use a [documentação atual do mhoJS](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/overview) e os templates do [mhoCODE](https://docs.mhott.com/docs/dev-tools/mhocode). As páginas pedem login.

> [!WARNING]
> **Unmaintained repository.** These examples were written for the v1 software of MHO Keeper 3 devices and are kept for reference only. **Do not use the control examples on real pumps, motors, valves or other loads**: some have known faults. For new projects, see the [current mhoJS documentation](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/overview) (in Portuguese, login required).

## Se você já usa um destes exemplos

Confira a tabela e teste o programa em bancada, sem a carga ligada. Não deixe a segurança só no programa: use proteção elétrica independente, ligada direto no comando do contator. Para o software v1, consulte a [documentação antiga](https://docs.mhoeng.com/docs/2keeper/config_adv/mhojs/intro).

| Exemplo | O que pode acontecer | Onde ver hoje |
|---|---|---|
| [Timer periódico](mhojs-examples/3-control-logic/3.1-time-based/3.1.1-periodic-timer) | No software v2, a saída pode nem ligar; depois da primeira mudança de estado, ela liga e desliga a cada ciclo do programa. | [Temporizadores](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/timers) |
| [Agendador](mhojs-examples/3-control-logic/3.1-time-based/3.1.2-task-scheduler) | Do segundo horário em diante, os horários são ignorados ou trocados. Uma carga pode seguir o horário da outra. À meia-noite, as saídas podem pulsar e uma carga ligada pode ser desligada. No software v2, um horário lido errado ou o relógio sem acerto pode parar o programa, e a carga que estava ligada continua ligada. | [Temporizadores](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/timers) |
| [Comandos por MQTT](mhojs-examples/2-remote-commands) | Depois de reiniciar, as cargas religam sozinhas. Sem comunicação, a saída fica no último estado. No software v2, os comandos não chegam. | [M2M](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/m2m), [Memória](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/memory) e [Cloud](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/cloud) |
| [Keeper como Modbus Server](mhojs-examples/4-modbus/4.1-keeper-server) | Se o mestre para, as saídas ficam no último estado. | [Modbus](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/modbus#mbscontroldo) |
| [Driver CFW500](library/map/drivers/map_cfw500) | O arquivo tem erro de sintaxe e não carrega. Ele também não verifica falha nem comunicação do inversor. | [Modbus](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/functions/modbus) |

Os [exemplos de telemetria](mhojs-examples/1-custom-telemetry) não acionam saídas.
