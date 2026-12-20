# discrete-logic-antenna-controller

**RU** | [EN](#english)

Устройство управления углом поворота и углом наклона антенны по интерфейсу UART, реализованное исключительно на микросхемах жёсткой КМОП-логики серии **ЭКР1564** (функциональные аналоги **74HC**), без использования микроконтроллеров и ПЛИС.

## Основные характеристики

- **Интерфейс управления:** UART, 9600 бод (3 пакета по 1 байту полезных данных, 1 старт-бит, 1 стоп-бит)
- **Разрядность задания угла:** 12 бит на каждую ось (точность лучше 0,1°)
- **Тактовая частота передискретизации:** 2,4576 МГц (кварцевый резонатор HC-49U)
- **Обратная связь:** 2 абсолютных энкодера с интерфейсом SSI (используются 12 старших бит)
- **Элементная база:** 36 микросхем серии ЭКР1564 (аналоги 74HC4060, 74HC595, 74HC4017, 74HC574, 74HC85, 74HC161, 74HC164, 74HC74, 74HC04, 74HC08, 74HC32) в корпусах DIP-14 / DIP-16 / DIP-20
- **САПР и моделирование:** KiCad, Micro-Cap

## Архитектура

1. **Узел приёма и десериализации UART** — скользящий фильтр подавления помех, синхронизация и передискретизация на частоте 2,4576 МГц, десериализация трёх последовательных байтов и формирование сигналов окончания байта.
2. **Узел приёма сигналов обратной связи (2 канала)** — преобразование последовательного кода SSI от двух энкодеров в параллельный 12-битный код.
3. **Узел хранения и сравнения данных** — фиксация 24 бит целевых углов в восьмеричных D-триггерах и поразрядное сравнение с текущим положением на каскадах 4-разрядных компараторов для формирования сигналов управления двигателями.

## Параметры печатной платы

- **Габариты:** 140 × 105 мм
- **Слои:** 2 слоя (двухсторонняя трассировка, выводной монтаж THT / DIP)
- **Ширина дорожки / зазор:** 0,4 мм / 0,4 мм
- **Переходные отверстия:** 0,3 мм / 0,6 мм
- **Толщина меди:** 0,035 мм
- **Класс точности:** 3 класс по ГОСТ Р 53429-2009

## Состав репозитория

### Документация
- `Отчет.pdf` — пояснительная записка с описанием алгоритма, узлов и результатов моделирования
- `Структурная схема.pdf` — структурная схема устройства
- `Schematic.pdf` — электрическая принципиальная схема
- `Спецификация.pdf` — перечень элементов
- `Плата печатная.pdf` — комплект чертежей печатной платы

### Исходники KiCad
- `Принцип по листам.kicad_pro`, `Принцип по листам.kicad_sch` — проект и головной лист иерархической схемы
- `приемник_uart.kicad_sch` — лист узла приёма и десериализации UART
- `прием_обратной_связи.kicad_sch` — лист узла приёма сигналов обратной связи SSI
- `GOSTKYRS.kicad_sym` — библиотека условных графических обозначений
- `Плата печатная.kicad_pro`, `Плата печатная.kicad_pcb` — проект и разводка печатной платы

### Производство и моделирование
- `Gerber.zip` — Gerber-файлы и сверловка
- `Узел приема.cir` — модель узла приёма UART в Micro-Cap
- `Узел обратной.cir` — модель узла обратной связи в Micro-Cap
- `Схема в сборе.cir` — общая модель устройства в Micro-Cap

## Планы на ревизию v2.0

- Добавить блокировочные конденсаторы 0,1 мкФ у выводов питания каждого корпуса логики
- Добавить крепёжные отверстия по углам платы
- Перевести элементную базу на SMD-корпуса (SOIC / TSSOP)

---

<a id="english"></a>

[RU](#discrete-logic-antenna-controller) | **EN**

A 2-axis antenna azimuth and tilt controller with a UART command interface, built purely on discrete **EKR1564** CMOS logic ICs (functional equivalents of the **74HC** series), without microcontrollers or FPGAs.

## Key Specifications

- **Control interface:** UART, 9600 baud (3 frames, 1 payload byte each, 1 start bit, 1 stop bit)
- **Target angle resolution:** 12 bits per axis (better than 0.1° resolution)
- **Oversampling clock:** 2.4576 MHz (HC-49U quartz crystal)
- **Feedback:** 2 absolute encoders with SSI interface (12 MSBs used)
- **Logic ICs:** 36 EKR1564-series ICs (74HC4060, 74HC595, 74HC4017, 74HC574, 74HC85, 74HC161, 74HC164, 74HC74, 74HC04, 74HC08, 74HC32 equivalents) in DIP-14 / DIP-16 / DIP-20 packages
- **EDA & simulation:** KiCad, Micro-Cap

## Architecture

1. **UART Receiver & Deserializer** — sliding glitch filter, synchronization and 2.4576 MHz oversampling, deserialization of three consecutive bytes, and end-of-byte strobe generation.
2. **Feedback Receiver (2 channels)** — converts serial SSI data from both encoders into parallel 12-bit words.
3. **Storage & Magnitude Comparator** — latches 24 bits of target coordinates into octal D flip-flops and compares them against current encoder readings using cascaded 4-bit magnitude comparators to drive motor control outputs.

## PCB Parameters

- **Board size:** 140 × 105 mm
- **Layers:** 2-layer PCB (through-hole THT / DIP assembly)
- **Trace width / clearance:** 0.4 mm / 0.4 mm
- **Via drill / pad diameter:** 0.3 mm / 0.6 mm
- **Copper thickness:** 0.035 mm (1 oz)
- **Precision class:** Class 3 per GOST R 53429-2009

## Repository Contents

### Documentation
- `Отчет.pdf` — technical report covering the algorithm, functional blocks, and simulation results
- `Структурная схема.pdf` — system block diagram
- `Schematic.pdf` — full electrical schematic
- `Спецификация.pdf` — bill of materials (BOM)
- `Плата печатная.pdf` — PCB drawing set

### KiCad Sources
- `Принцип по листам.kicad_pro`, `Принцип по листам.kicad_sch` — project and root hierarchical schematic sheet
- `приемник_uart.kicad_sch` — UART receiver and deserializer sheet
- `прием_обратной_связи.kicad_sch` — SSI feedback receiver sheet
- `GOSTKYRS.kicad_sym` — custom schematic symbol library
- `Плата печатная.kicad_pro`, `Плата печатная.kicad_pcb` — PCB project and layout

### Manufacturing & Simulation
- `Gerber.zip` — Gerber and drill files
- `Узел приема.cir` — Micro-Cap simulation model of the UART receiver
- `Узел обратной.cir` — Micro-Cap simulation model of the feedback receiver
- `Схема в сборе.cir` — full-system Micro-Cap simulation model

## Planned for v2.0

- Add 0.1 µF decoupling capacitors next to the power pins of every logic IC
- Add corner mounting holes
- Migrate components to SMD packages (SOIC / TSSOP)
