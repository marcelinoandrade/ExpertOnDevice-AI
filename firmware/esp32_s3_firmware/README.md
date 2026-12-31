# ESP32-S3 Firmware — ExpertOnDevice-AI (S3 Lite)

Versão para **ESP32-S3** focada em fluidez, interações de áudio, conectividade e eficiência energética com hardware acessível.
Nesta versão, a plataforma suporta **Display LCD com Tela Touch**, **SD Card para armazenamento offline**, **Captive Portal**, **SNTP** e gestão de energia com **Deep Sleep**.

## Hardware compatível

| Componente | Detalhe |
|---|---|
| SoC | ESP32-S3 (Wi-Fi nativo) + PSRAM (Recomendado 8MB) |
| Microfone | INMP441 ou integrado à placa via I2S |
| Armazenamento | Módulo Micro SD via SPI |
| Display | Painel LCD SPI (ex: ST7789) com Touch I2C (ex: CST816S) |
| Custo estimado | ~U$20 a U$35 dependendo do kit |

> Homologado para placas como **ESP32-S3-Touch-LCD-1.28** e similares.

## Diferenças em relação ao P4

| Feature | ESP32-S3 | ESP32-P4-EYE |
|---|---|---|
| Câmera | ❌ | ✅ 2MP |
| Display LVGL | ✅ ST7789/SPI | ✅ MIPI-DSI |
| SD Card | ✅ SPI | ✅ SDIO |
| Captive Portal | ✅ | ✅ |
| SNTP / RTC | ✅ | ✅ |
| Wi-Fi | Nativo STA | Via C6 (ESP-Hosted) |
| Deep Sleep | ✅ Implementado (medição laboratorial não publicada) | ❌ |

## Arquitetura de Software

O firmware do ESP32-S3 separa aquisição de áudio, interface gráfica, conectividade e armazenamento em cartão SD:

- **Gestão de PSRAM:** Buffers pesados (áudio RAW, encoding Base64 e strings JSON maiores) utilizam `PSRAM` externa (`MALLOC_CAP_SPIRAM`), preservando a RAM interna do S3.
- **Concorrência e Filas (FreeRTOS):** A separação entre o núcleo da aplicação e os drivers (como LVGL) utiliza fila de eventos, com acesso ao barramento SPI (display e SD) protegido por mutex (`bsp_lvgl_lock()`).
- **Armazenamento Oportunista Offline:** A escrita de áudios `.WAV` e logs (`CHAT.TXT`) no cartão SD ocorre de forma assíncrona em janelas ociosas após a resposta da API.
- **Push-to-Talk e Resposta Preservada:** Acionamento de gravação vinculado ao estado físico do botão; a última resposta permanece visível no display até a interação seguinte.
- **Deep Sleep:** Após inatividade (concluídas as gravações pendentes no SD Card), o firmware desinicializa periféricos e entra em *deep sleep*, com retorno via `Wake-On-Pin` Ext1.

## Build e Gravação

```bash
# Ativar ESP-IDF v5.5.1
. activate_esp_idf.ps1          # Windows
. $HOME/esp/esp-idf/export.sh   # Linux/Mac

# Compilação padrão
idf.py -p <PORTA> build flash monitor
```

---
← [Voltar ao projeto principal](../../README.md)
