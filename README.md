# 📊 MT5 Portfolio Dashboard — Panel de gestión de bots en MetaTrader 5

Panel de escritorio integrado en MT5 para **visualizar, buscar y gestionar todos tus Expert Advisors activos** desde un único panel. Detecta automáticamente cada bot con su Magic Number, permite cerrar posiciones + gráfico con un clic y exportar el mapeo completo a `.txt`.

---

## ✨ Features

- 🔍 **Búsqueda en tiempo real** — Filtra bots por nombre o Magic Number al instante
- 🔢 **Auto-detección de Magic Numbers** — Lee el `.tpl` de cada chart para extraer el magic sin intervención manual
- 📋 **Tabla con scroll** — Lista todos los EAs activos con columnas Magic Number · Archivo `.ex5` · Acción
- ☠️ **Kill con confirmación** — Modal de confirmación antes de cerrar posiciones + gráfico; sin deshacer
- 📥 **Export TXT** — Guarda el mapeo completo `Nombre .ex5 | Magic Number` en `MQL5\Files\` con un clic
- 🔄 **Escaneo automático** — Actualiza la lista cada 2 s para reflejar cambios en tiempo real
- 📐 **Responsive** — Se adapta al tamaño del panel al redimensionar el chart
- 🎨 **Diseño premium** — Paleta near-black + cyan, sin elementos nativos de MT5 visibles

---

## 🛠️ Stack / Tecnologías

![MQL5](https://img.shields.io/badge/MQL5-Expert_Advisor-00d9ff?style=flat-square&logo=metatrader&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader_5-compatible-00d9ff?style=flat-square)

---

## 🚀 Instalación

1. Copia `Master_Portfolio_Dashboard.mq5` a tu carpeta de Experts:
   ```
   MQL5\Experts\
   ```
2. Abre MetaEditor (F4 desde MT5) y compila el archivo con **F7**
3. En MT5, abre un chart en cualquier símbolo y arrastra el EA desde el panel de Navegación
4. El panel carga automáticamente y detecta todos los bots activos

> Compatible solo con **MetaTrader 5** en Windows.

---

## 💻 Uso

### Panel principal

| Columna | Descripción |
|---|---|
| **Magic Number** | ID único del EA, detectado automáticamente vía `.tpl` |
| **Archivo .ex5** | Nombre del Expert Advisor corriendo en ese chart |
| **Acción** | Botón `KILL` — abre modal de confirmación antes de cerrar |

- **Barra de búsqueda** — Escribe nombre o número para filtrar al instante
- **Botón `>> TXT`** — Exporta la lista completa a `MQL5\Files\portfolio_FECHA.txt`
- **Scroll** — Rueda del ratón o scrollbar lateral; soporta hasta 30 filas visibles

### Export TXT

Al pulsar `>> TXT` se genera un archivo como:

```
Portfolio Manager Pro — Mapeo de Bots
Exportado: 2026.05.23 14:30
Total: 3 bots
================================================================
ARCHIVO .EX5                                      | MAGIC NUMBER
================================================================
GoldBot_H1_v4                                     | 12345
DAX_Bidireccional                                 | 67890
EURUSD_Scalper                                    | 11111
================================================================
```

El path exacto del archivo se imprime en el **Journal** de MT5.

---

## 📐 Arquitectura

```
master-portfolio-dashboard/
├── Master_Portfolio_Dashboard.mq5   # EA completo — UI + lógica
└── README.md
```

**Flujo interno:**

```
OnInit → Scan() → ParseMagic() por chart
       ↓
ChartSaveTemplate → lee .tpl → extrae MagicNumber=X
       ↓
Tabla: Magic · Nombre · KILL button
       ↓
KILL click → ShowConfirm() → KillBot() → cierra posiciones → ChartClose()
       ↓
>> TXT → ExportToTxt() → MQL5\Files\portfolio_FECHA.txt
```

---

## 📄 Licencia

[MIT](LICENSE) — Libre para uso personal y comercial.
