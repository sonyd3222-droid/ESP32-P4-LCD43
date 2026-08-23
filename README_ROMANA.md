# ESP32-P4-WIFI6-Touch-LCD-4.3 — proiect oficial LVGL

Acest proiect este pornit direct din exemplul oficial Waveshare `08_lvgl_demo_v9` pentru placa ESP32-P4-WIFI6-Touch-LCD-4.3.

## Configurație

- Target: `esp32p4`
- Waveshare BSP: `1.0.1`
- LVGL: `9.5.0`
- ESP-IDF: proiectul oficial este pregătit pentru ESP-IDF 5.4.0; documentația Waveshare recomandă ESP-IDF pentru această placă.
- Flash: 32 MB
- PSRAM: activ

## Compilare

Din folderul proiectului:

```bash
idf.py set-target esp32p4
idf.py build
```

Pentru încărcare pe placă:

```bash
idf.py -p COMX flash monitor
```

înlocuiește `COMX` cu portul plăcii.

## Ce face

Inițializează display-ul prin BSP-ul oficial, pornește backlight-ul și rulează `lv_demo_benchmark()` pe ecran.

Nu au fost schimbate pinii display-ului, driverul MIPI-DSI sau configurația touch; acestea rămân gestionate de BSP-ul oficial Waveshare.
