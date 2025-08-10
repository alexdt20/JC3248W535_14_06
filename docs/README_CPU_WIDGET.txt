Инструкция по добавлению виджета CPU в проект

1. Создайте файл esp32_perfmon.h в папке src/src/Perfmon/:
```cpp
#ifndef ESP32_PERFMON_H
#define ESP32_PERFMON_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

esp_err_t perfmon_start();
uint32_t perfmon_get_cpu_usage(uint8_t core);

#ifdef __cplusplus
}
#endif

#endif
```

2. Создайте файл perfmon.c в той же папке:
```cpp
#include "esp32_perfmon.h"
#include <Arduino.h>
#include <stdio.h>

#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_freertos_hooks.h"
#include "sdkconfig.h"

#include "esp_log.h"
static const char *TAG = "perfmon";

static uint64_t idle0Calls = 0;
static uint64_t idle1Calls = 0;
static uint32_t lastCpu0 = 0;
static uint32_t lastCpu1 = 0;
static uint32_t lastUpdate = 0;

// Буфер для сглаживания значений
#define SMOOTH_BUFFER_SIZE 5
static uint32_t cpu0Buffer[SMOOTH_BUFFER_SIZE] = {0};
static uint32_t cpu1Buffer[SMOOTH_BUFFER_SIZE] = {0};
static uint8_t bufferIndex = 0;

// Определяем MaxIdleCalls в зависимости от частоты CPU
#if defined(CONFIG_ESP32_DEFAULT_CPU_FREQ_240)
static const uint64_t MaxIdleCalls = 1855000;
#elif defined(CONFIG_ESP32_DEFAULT_CPU_FREQ_160)
static const uint64_t MaxIdleCalls = 1233100;
#elif defined(CONFIG_ESP32S3_DEFAULT_CPU_FREQ_240)
static const uint64_t MaxIdleCalls = 1855000;
#elif defined(CONFIG_ESP32S3_DEFAULT_CPU_FREQ_160)
static const uint64_t MaxIdleCalls = 1233100;
#else
static const uint64_t MaxIdleCalls = 1855000;
#endif

static bool idle_task_0()
{
    idle0Calls += 1;
    return false;
}

static bool idle_task_1()
{
    idle1Calls += 1;
    return false;
}

static uint32_t calculateAverage(uint32_t* buffer) {
    uint32_t sum = 0;
    for(int i = 0; i < SMOOTH_BUFFER_SIZE; i++) {
        sum += buffer[i];
    }
    return sum / SMOOTH_BUFFER_SIZE;
}

uint32_t perfmon_get_cpu_usage(uint8_t core) {
    uint32_t currentMillis = millis();
    
    if (currentMillis - lastUpdate >= 1000) {
        float idle0 = idle0Calls;
        float idle1 = idle1Calls;
        
        idle0Calls = 0;
        idle1Calls = 0;
        
        uint32_t cpu0, cpu1;
        
        if (idle0 > MaxIdleCalls) {
            cpu0 = 0;
        } else {
            cpu0 = 100 - (idle0 * 100 / MaxIdleCalls);
        }
        
        if (idle1 > MaxIdleCalls) {
            cpu1 = 0;
        } else {
            cpu1 = 100 - (idle1 * 100 / MaxIdleCalls);
        }
        
        if (cpu0 > 100) cpu0 = 100;
        if (cpu1 > 100) cpu1 = 100;
        
        cpu0Buffer[bufferIndex] = cpu0;
        cpu1Buffer[bufferIndex] = cpu1;
        bufferIndex = (bufferIndex + 1) % SMOOTH_BUFFER_SIZE;
        
        lastCpu0 = calculateAverage(cpu0Buffer);
        lastCpu1 = calculateAverage(cpu1Buffer);
        
        lastUpdate = currentMillis;
        
        printf("[CPU] Core 0 (Audio): %d%%, Core 1 (Main): %d%%, Average: %d%%\n", 
               lastCpu0, lastCpu1, (lastCpu0 + lastCpu1) / 2);
    }
    
    return (lastCpu0 + lastCpu1) / 2;
}

esp_err_t perfmon_start()
{
    ESP_ERROR_CHECK(esp_register_freertos_idle_hook_for_cpu(idle_task_0, 0));
    ESP_ERROR_CHECK(esp_register_freertos_idle_hook_for_cpu(idle_task_1, 1));
    return ESP_OK;
}
```

3. Добавьте в platformio.ini следующие флаги:
```ini
build_flags =
    -DCONFIG_FREERTOS_USE_TRACE_FACILITY=1
    -I src/src/Perfmon
```

4. В файле displayAXS15231B.cpp добавьте:
```cpp
#include "../Perfmon/esp32_perfmon.h"

// В методе initDisplay():
void DspCore::initDisplay() {
    // ... существующий код ...
    
    // Инициализация CPU виджета
    cpuWidget.init(cpuConf, 20, false, config.theme.rssi, config.theme.background);
    cpuWidget.setActive(true);
    
    // Запускаем мониторинг CPU
    perfmon_start();
    
    // ... остальной код ...
}

// В методе loop():
void DspCore::loop(bool force) {
    static uint32_t lastCpuUpdate = 0;
    static uint32_t lastValue = 0;
    
    if (millis() - lastCpuUpdate >= 1000) {
        uint32_t cpuUsage = perfmon_get_cpu_usage(0);
        
        if (cpuUsage != lastValue || force) {
            char buf[20];
            snprintf(buf, sizeof(buf), "CPU: %d%%", cpuUsage);
            cpuWidget.setText(buf);
            lastValue = cpuUsage;
            
            if (force) {
                cpuWidget.setActive(true);
            }
        }
        lastCpuUpdate = millis();
    }
    
    if (display.mode() == PLAYER) {
        cpuWidget.setActive(true);
    } else {
        cpuWidget.setActive(false);
    }
}
```

5. В файле widgets.h добавьте конфигурацию виджета:
```cpp
// Конфигурация виджета CPU
static const widgetConfig_t cpuConf = {
    .width = 100,
    .height = 20,
    .widget = {
        .textsize = 2,
        .textcolor = 0xFFFF,
        .background = 0x0000
    }
};
```

6. Настройка позиции виджета:
```cpp
// В методе initDisplay() после инициализации виджета:
cpuWidget.setPosition(10, 10);  // x=10, y=10 от левого верхнего угла
```

Принцип работы:
1. Система считает количество вызовов idle-задач для каждого ядра
2. На основе этого рассчитывается загрузка CPU
3. Значения сглаживаются по 5 последним измерениям
4. Виджет обновляется каждую секунду
5. Показывается средняя загрузка обоих ядер

Настройка виджета:
- Позиция: используйте setPosition(x, y) для размещения виджета
- Размер: настраивается в cpuConf (width и height)
- Шрифт: textsize в cpuConf (1-4)
- Цвета: textcolor и background в cpuConf
- Обновление: каждую секунду в методе loop()
- Видимость: только на странице плеера

возможная отладка (раскомментировать строки):
- В Serial Monitor будут выводиться значения загрузки каждого ядра и среднее значение
- Формат: [CPU] Core 0 (Audio): XX%, Core 1 (Main): XX%, Average: XX%

Примечания:
- Виджет активен только на странице плеера
- Значения обновляются каждую секунду
- Используется сглаживание для устранения скачков
- Учитывается загрузка обоих ядер процессора
- Виджет использует тот же стиль, что и RSSI виджет (config.theme.rssi) 