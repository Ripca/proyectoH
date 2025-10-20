# Dashboard de Pronóstico - Datos Reales

## 📊 Descripción

Aplicación Python completa que procesa los registros proporcionados en formatos (CSV, JSON, XML) y genera pronósticos precisos usando algoritmos ARIMA.

### ✨ Características

- ✅ **Múltiples formatos**: CSV, JSON, XML
- ✅ **Algoritmos avanzados**: ARIMA 
- ✅ **Dashboard interactivo**: Interfaz web moderna y responsiva
- ✅ **Análisis profundo**: Estadísticas, tendencias, pronósticos
---

## 🛠️ Instalación

### Paso 1: Instalar Python (si no lo tienes)

### Paso 2: Instalar dependencias
```bash
cd python_project
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

---

## ▶️ Ejecución

```bash
python app.py
```

Luego abre en tu navegador:
```
http://localhost:5000
```
---

## Primera Ejecución


La primera vez que ejecutes la aplicación:
1. Cargará TODOS los archivos (CSV, JSON, XML)
2. Normalizará y procesará los registros (quitando las tildes que tienen algunas categorías en los nombres para dejar todo sin tilde)
3. Agregará datos por semana

**Verás en consola:**
```
============================================================
🚀 INICIANDO APLICACIÓN DE PRONÓSTICO
============================================================

🤖 Inicializando Forecaster...
✓ Forecaster listo

 * Running on http://127.0.0.1:5000
```

---

## 🌐 Interfaz Web

### Dashboard
- **Estadísticas**: Total de transacciones, monto, categorías
- **Gráficos**: Tendencias generales y distribución

### Análisis
- Selecciona una categoría
- Ve serie temporal y estadísticas detalladas
- Media, desviación estándar, mín/máx

### Pronósticos
- Selecciona categoría y horizonte (1-52 semanas)
- Visualiza pronóstico ARIMA con intervalo de confianza
- Compara histórico vs predicción

### Datos
- Tabla completa de datos agregados por semana
- Todos los formatos procesados juntos

---

## 🔧 Configuración

### Puerto
Por defecto: `5000`

---

## 📊 Datos Procesados

### Archivos Cargados
- **CSV**: 4 archivos (2022-2025) 
- **JSON**: 4 archivos (2022-2025)
- **XML**: 4 archivos (2022-2025)

---

## Solución a posibles Problemas

### Error: "ModuleNotFoundError: No module named 'flask'"
```bash
pip install -r requirements.txt
```

### Error: "Port 5000 already in use"
```bash
# Cambiar puerto en app.py o usar:
python app.py --port 8000
```

### Limpiar el caché
```bash
# Eliminar archivo de caché
rm data/.cache_data.pkl
```

---

## Algoritmos Utilizados

### ARIMA (AutoRegressive Integrated Moving Average)
- Análisis de series temporales
- Búsqueda automática de parámetros óptimos
---

⚠️ Nota sobre Base de Datos

Originalmente se contemplaba almacenar y consultar los registros desde una base de datos, pero por motivos de tiempo se optó por procesar los archivos directamente (CSV, JSON y XML).
Todos los datos se cargan y agregan en memoria.