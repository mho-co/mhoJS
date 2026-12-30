# Comandos remotos por MQTT

> [!WARNING]
> **Não use este exemplo em equipamento real.** No `mqtt-custom-setDO.js`, as cargas religam sozinhas depois de uma queda de energia. Ele também pode ligar cargas na primeira execução, se a memória tiver dados de outro programa. Nele e no `mqtt-m2m.js`, a saída fica no último estado se a comunicação cair. No software v2, os comandos não chegam, porque a função `mqtt_subscribe` não é mais chamada. Exemplo antigo (v1), sem manutenção: veja a [documentação atual do mhoJS](https://docs.mhott.com/docs/iot-devices/system/advanced/mhojs/overview).
