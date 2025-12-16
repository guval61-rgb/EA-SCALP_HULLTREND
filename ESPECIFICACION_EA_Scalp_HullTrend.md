# Martim_INFORME_FINAL_EURUSD.txt

## CONTEXTO PROYECTO

**Proyecto:** Martim - Análisis exhaustivo EURUSD 2 años (696,560 registros)
**Objetivo:** EA scalping alta frecuencia basado en HullTrend
**Datos analizados:** dic 2023 - dic 2025

**Informes disponibles:**
- INFORME FINAL: https://raw.githubusercontent.com/guval61-rgb/Scalpers/main/Martim_INFORME_FINAL_EURUSD.txt
- ANATOMÍA TENDENCIAS: https://raw.githubusercontent.com/guval61-rgb/Scalpers/main/Martim_ANATOMIA_TENDENCIAS.txt

**CSV datos históricos:** `Martim_Data_EURUSD_2023.12.11.csv` (en proyecto)

---

## HALLAZGOS CLAVE DEL ANÁLISIS

### Timeframe Seleccionado: M5

**Razones:**
- Vela promedio: 2.69 pips (balance perfecto)
- HullTrend 1-3 velas: 66.4% de casos
- Tendencia promedio: 10.1 velas = 50 minutos
- Impulso inicial: 20.78 pips (velocidad 2.82 pips/vela)
- Retrocesos normales: 7.51 pips (36% impulso)
- 40-50 señales/día (alta frecuencia)

**Descartados:**
- M1: Solo 1.46p/vela, cuerpo 0.08p (ruido extremo)
- M15/M30: Demasiado lentos (4-12 horas/tendencia), R:R imposible para scalping

### Problema Crítico Detectado

**Cuerpo velas microscópico en TODOS los TF:**
- M5: Cuerpo 0.14p, mechas 1200% más grandes
- **Conclusión:** NO usar dirección cierre vela, usar HullTrend + extremos (High/Low)

### Retrocesos Fibonacci (M5)

| Profundidad | Frecuencia | % Continúa | Acción EA |
|-------------|------------|------------|-----------|
| 0-23% | 13,856 | 39.4% | MANTENER |
| 23-38% | 7,356 | 36.4% | MANTENER |
| 38-50% | 4,006 | 38.2% | PRECAUCIÓN |
| 50-62% | 3,881 | 35.6% | SALIR 50% |
| >62% | 7,525 | 40.0% | SALIR 100% |

### Señales Agotamiento (M5)

- Desaceleración >30%: 27.4% tendencias
- Mechas deterioran: 51.3% tendencias
- Patrón reversión 3 velas: 34.6% casos

**Regla:** 2+ señales = iniciar salida escalonada

### Consolidaciones

- 3-8 velas pequeñas dentro tendencia: 100% continúa
- >9 velas pequeñas: señal posible reversión
- Rompimiento consolidaciones: 50/50 (sin sesgo direccional)

---

## ESPECIFICACIONES EA SCALP_HULLTREND

### Información General

```
Nombre: Scalp_HullTrend.mq4
Versión: 1.0
Timeframe: M5
Par: EURUSD (extensible a otros)
Magic Number: 77001
```

### Indicadores Requeridos

**HullTrend:**
- Archivo: `HullTrend.mq4` (debe estar en carpeta Indicators)
- Período: 7
- Valores: 1 (alcista), -1 (bajista), 0 (neutro - ignorar)

**ATR (Average True Range):**
- Período: 14
- Uso: Detección desaceleración y volatilidad

---

## LÓGICA ENTRADA

### Condiciones Obligatorias

1. **Cambio HullTrend:**
   - De -1 a 1 (señal COMPRA)
   - De 1 a -1 (señal VENTA)
   - Ignorar si origen es 0 (neutro)

2. **Confirmación 2 velas:**
   - Última vela: dirección = señal HT
   - Penúltima vela: dirección = señal HT
   - **Dirección vela:** Comparar High/Low con vela anterior (NO usar Close)
   - Alcista: High[0] > High[1]
   - Bajista: Low[0] < Low[1]

3. **Filtro consolidación:**
   - NO entrar si últimas 5 velas son "pequeñas"
   - Pequeña = tamaño < 70% promedio ATR(14)

4. **Una posición a la vez:**
   - Cerrar posición opuesta si existe
   - Solo 1 posición activa por Magic Number

### Parámetros Entrada

```mql4
extern int HullTrend_Period = 7;
extern int Confirmation_Candles = 2;
extern double Consolidation_Threshold = 0.7; // 70% ATR
extern int ATR_Period = 14;
```

---

## GESTIÓN POSICIÓN

### Take Profit

**TP Base:**
- Mínimo: 7 pips
- Objetivo: 10 pips

**Trailing Stop:**
- Activar cuando: Profit >= 5 pips
- Step: 3 pips
- Stop Loss trailing: -5 pips desde máximo alcanzado

```mql4
extern double TP_Pips = 10.0;
extern double Trailing_Start = 5.0;
extern double Trailing_Step = 3.0;
extern double Trailing_Stop = 5.0;
```

### Stop Loss

**SL Inicial:** 10 pips desde entrada

```mql4
extern double SL_Pips = 10.0;
```

### Salida Parcial por Retroceso

**Trigger:** Retroceso > 50% del máximo profit alcanzado

**Acción:**
- Cerrar 50% lote
- Mantener 50% restante con trailing activado

**Ejemplo:**
- Entrada: 1.0850
- Máximo alcanzado: 1.0858 (+8 pips)
- Retroceso a: 1.0854 (+4 pips)
- Retroceso = 50% → Cerrar 50% posición

```mql4
extern bool Enable_Partial_Close = true;
extern double Retracement_Close_Percent = 50.0; // % retroceso que dispara cierre
```

### Salida por Señales Agotamiento

**Señal 1 - Desaceleración:**
- Comparar velocidad últimas 3 velas vs primeras 3 velas del trade
- Si velocidad actual < 70% velocidad inicial → Flag activo

**Señal 2 - Mechas contra-tendencia:**
- COMPRA: Mecha superior > 130% mecha inferior en últimas 2 velas
- VENTA: Mecha inferior > 130% mecha superior en últimas 2 velas

**Señal 3 - HullTrend opuesto:**
- HullTrend cambia a dirección contraria

**Acción combinada:**
- 1 señal: Activar trailing agresivo (step 1 pip)
- 2 señales: Cerrar 50%
- 3 señales: Cerrar 100%

```mql4
extern bool Enable_Exhaustion_Exit = true;
extern double Deceleration_Threshold = 0.7; // 70% velocidad inicial
extern double Wick_Deterioration_Ratio = 1.3; // 130%
```

---

## GESTIÓN RIESGO

### Tamaño Lote

**Método 1 - Fijo:**
```mql4
extern double Fixed_Lot = 0.01;
```

**Método 2 - Porcentaje capital (futuro):**
```mql4
extern bool Use_Money_Management = false;
extern double Risk_Percent = 1.0; // 1% del balance por trade
```

### Límites Operación

```mql4
extern int Max_Trades_Per_Day = 20; // Límite diario
extern string Trading_Hours = "00:00-23:59"; // Horario permitido (formato HH:MM-HH:MM)
extern bool Trade_Monday = true;
extern bool Trade_Tuesday = true;
extern bool Trade_Wednesday = true;
extern bool Trade_Thursday = true;
extern bool Trade_Friday = true;
```

---

## LOGGING Y MONITOREO

### Archivo Log CSV

**Formato:** `Scalp_HullTrend_Trades_YYYY.MM.DD.csv`

**Columnas:**
```
Ticket, OpenTime, CloseTime, Type, OpenPrice, ClosePrice, SL, TP, Lots, 
Profit, Pips, Duration_Minutes, HT_Signal, Entry_Reason, Exit_Reason, 
Max_Profit_Pips, Max_Drawdown_Pips, Retracement_Percent, Exhaustion_Signals
```

### Panel Visual (Opcional V2)

- Posición actual: Ticket, tipo, profit
- Estadísticas sesión: Trades, Win%, Profit
- Señales activas: HT actual, confirmación, filtros

---

## ESTRUCTURA CÓDIGO

### Variables Globales

```mql4
// Control operación
datetime lastBarTime = 0;
int magicNumber = 77001;

// Tracking posición
int currentTicket = 0;
double entryPrice = 0;
double maxProfit = 0;
double entryVelocity = 0;
int exhaustionFlags = 0;

// Estadísticas
int tradesDay = 0;
datetime lastTradeDate = 0;
```

### Funciones Principales

```mql4
int OnInit()
void OnDeinit(const int reason)
void OnTick()

// Trading
bool CheckEntryConditions()
void OpenPosition(int signal)
void ManageOpenPosition()
void ClosePosition(string reason)
void ClosePartialPosition(double percent, string reason)

// Análisis
int GetHullTrendSignal()
bool CheckConfirmation(int signal)
bool IsConsolidation()
double CalculateVelocity(int startBar, int endBar)
bool CheckDeceleration()
bool CheckWickDeterioration()
int CountExhaustionSignals()

// Utilidades
double CalculateLotSize()
bool IsTradingTime()
int CountTodayTrades()
void LogTrade()
double PipsToPrice(double pips)
double PriceToPips(double price)
```

---

## FLUJO OPERACIÓN OnTick()

```
1. Verificar si es nueva vela (lastBarTime)
2. Verificar horario trading permitido
3. Verificar límite trades diarios

SI HAY POSICIÓN ABIERTA:
   4. Actualizar maxProfit
   5. Verificar trailing stop
   6. Verificar retroceso (cierre parcial)
   7. Verificar señales agotamiento (cierre escalonado)

SI NO HAY POSICIÓN:
   8. Verificar cambio HullTrend
   9. Verificar confirmación 2 velas
   10. Verificar NO consolidación
   11. Abrir posición si todas las condiciones OK

12. Actualizar panel visual (si implementado)
```

---

## PARÁMETROS DEFAULT RECOMENDADOS

```mql4
// Indicadores
extern int HullTrend_Period = 7;
extern int ATR_Period = 14;

// Entrada
extern int Confirmation_Candles = 2;
extern double Consolidation_Threshold = 0.7;

// Gestión posición
extern double TP_Pips = 10.0;
extern double SL_Pips = 10.0;
extern double Trailing_Start = 5.0;
extern double Trailing_Step = 3.0;
extern double Trailing_Stop = 5.0;

// Salidas avanzadas
extern bool Enable_Partial_Close = true;
extern double Retracement_Close_Percent = 50.0;
extern bool Enable_Exhaustion_Exit = true;
extern double Deceleration_Threshold = 0.7;
extern double Wick_Deterioration_Ratio = 1.3;

// Riesgo
extern double Fixed_Lot = 0.01;
extern int Max_Trades_Per_Day = 20;

// Días operación
extern bool Trade_Monday = true;
extern bool Trade_Tuesday = true;
extern bool Trade_Wednesday = true;
extern bool Trade_Thursday = true;
extern bool Trade_Friday = true;
```

---

## FASES DESARROLLO

### Fase 1 - Core (Prioridad ALTA)
- [x] Especificación completa
- [ ] Detección cambio HullTrend
- [ ] Confirmación 2 velas
- [ ] Filtro consolidación básico
- [ ] Apertura posición con SL/TP
- [ ] Trailing stop básico
- [ ] Cierre por señal opuesta HT
- [ ] Logging CSV básico

### Fase 2 - Gestión Avanzada (Prioridad MEDIA)
- [ ] Salida parcial por retroceso
- [ ] Detección desaceleración
- [ ] Detección deterioro mechas
- [ ] Cierre escalonado por señales agotamiento
- [ ] Límite trades diarios
- [ ] Filtro horario

### Fase 3 - Optimización (Prioridad BAJA)
- [ ] Panel visual
- [ ] Money management dinámico
- [ ] Backtesting automático
- [ ] Optimización parámetros

---

## TESTING INICIAL

### Backtesting Strategy Tester

**Configuración:**
- Par: EURUSD
- Timeframe: M5
- Período: 2024.01.01 - 2024.12.31 (1 año)
- Modelo: Every tick (más preciso)
- Spread: Promedio histórico o fijo 1.5 pips

**Métricas objetivo:**
- Win Rate: >45%
- Profit Factor: >1.2
- Max Drawdown: <15%
- Trades/mes: >100

### Forward Testing Demo

**Después backtesting exitoso:**
- Cuenta demo EURUSD
- Período: 1 mes mínimo
- Monitoreo diario
- Ajuste parámetros según comportamiento real

---

## NOTAS IMPORTANTES

1. **NO usar Close price para dirección vela** - usar High/Low comparison
2. **HullTrend período 7 óptimo** - período 10 muy similar pero menos señales
3. **Consolidaciones 3-8 velas son NORMALES** - no salir prematuramente
4. **Retrocesos hasta 50% son NORMALES** - mantener posición
5. **M5 único timeframe viable** - otros TF requieren estrategia diferente

---

## ARCHIVOS PROYECTO

```
/mnt/project/
├── Martim_Data_EURUSD_2023.12.11.csv (datos análisis)
├── ESPECIFICACION_EA_Scalp_HullTrend.md (este documento)
└── Informes/
    ├── Martim_INFORME_FINAL_EURUSD.txt
    └── Martim_ANATOMIA_TENDENCIAS.txt

A crear:
/Experts/
└── Scalp_HullTrend.mq4

/Indicators/
└── HullTrend.mq4 (debe existir)

/Files/
└── Scalp_HullTrend_Trades_YYYY.MM.DD.csv (logs)
```

---

## CONTACTO DESARROLLO

**Desarrollador:** Claude (Anthropic)
**Usuario:** Guido
**Fecha especificación:** 2025-12-16
**Versión documento:** 1.0

---

FIN ESPECIFICACIÓN
