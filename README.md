# 🛒 Carrinho de Feira Inteligente - Firmware ESP32

Firmware do carrinho de feira automático com controle por MQTT.

## 🎯 Funcionalidades

- Conexão WiFi
- Comunicação MQTT com broker público
- Controle de trava elétrica (ABRIR/FECHAR)

## 📡 Tópicos MQTT

- carrinho/comandos → Recebe ABRIR e FECHAR
- carrinho/eventos → Envia notificações
- carrinho/respostas → Confirma comandos

## 🗂️ Estrutura

- include/ → Arquivos de cabeçalho (.h)
- src/ → Código fonte (.cpp)
