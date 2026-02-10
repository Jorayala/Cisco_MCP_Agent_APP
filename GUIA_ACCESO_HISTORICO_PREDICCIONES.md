# 📊 Guía de Acceso al Histórico de Predicciones

## Cisco MCP Agent App - Forecast History Access

---

## ✅ Opciones Disponibles

### **Opción 1: API REST Endpoints** (Recomendado)

Los endpoints están implementados y funcionando. Accede al histórico vía HTTP:

#### 1️⃣ **Listar Todas las Predicciones**
```bash
curl "http://localhost:8002/forecasts/" | jq
```

**Parámetros opcionales:**
- `resource_type`: `cpu`, `memory`, `health_score`
- `limit`: número de resultados (default: 50)

**Ejemplo con filtros:**
```bash
# Solo predicciones de CPU, últimas 10
curl "http://localhost:8002/forecasts/?resource_type=cpu&limit=10" | jq

# Predicciones de memoria
curl "http://localhost:8002/forecasts/?resource_type=memory&limit=20" | jq
```

**Respuesta:**
```json
[
  {
    "id": 2,
    "resource_type": "cpu",
    "current_value": 45.23,
    "predicted_value": 47.72,
    "horizon_hours": 2,
    "slo_threshold": 85.0,
    "will_violate": false,
    "time_to_violation_minutes": null,
    "model_version": "cts-simplified-1.0",
    "is_mock": false,
    "timestamp": "2025-11-30T20:16:52.694000",
    "forecast_metadata": null
  }
]
```

---

#### 2️⃣ **Ver Predicción Específica**
```bash
curl "http://localhost:8002/forecasts/2" | jq
```

**Incluye:**
- Datos de la predicción
- Serie temporal completa del forecast
- Cuantiles (percentiles 10%, 50%, 90%)

---

#### 3️⃣ **Estadísticas del Dashboard**
```bash
curl "http://localhost:8002/forecasts/dashboard/stats" | jq
```

**Retorna:**
```json
{
  "total_forecasts": 15,
  "forecasts_by_resource": {
    "cpu": 8,
    "memory": 5,
    "health_score": 2
  },
  "total_slo_violations": 3,
  "violations_by_resource": {
    "cpu": 2,
    "memory": 1
  },
  "avg_accuracy": 94.5,
  "last_forecast_time": "2025-11-30T20:16:52.694000"
}
```

---

#### 4️⃣ **Métricas de Precisión**
```bash
curl "http://localhost:8002/forecasts/accuracy/" | jq
```

**Retorna:**
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)
- Por tipo de recurso

---

#### 5️⃣ **Anomalías Recientes**
```bash
curl "http://localhost:8002/forecasts/anomalies/recent?hours=24" | jq
```

**Parámetros:**
- `hours`: últimas N horas (default: 24)

---

### **Opción 2: Consulta Directa a la Base de Datos SQLite**

La base de datos está en `/app/forecast.db` dentro del contenedor Docker.

#### Acceso desde el Contenedor:
```bash
# Entrar al contenedor
docker exec -it custom-agent-backend /bin/bash

# Ejecutar SQLite
sqlite3 /app/forecast.db

# Consultas SQL
.tables  # Ver tablas
.schema forecast_runs  # Ver estructura

# Listar últimas predicciones
SELECT 
    id,
    resource_type,
    current_value,
    predicted_value,
    horizon_hours,
    will_violate,
    timestamp
FROM forecast_runs
ORDER BY timestamp DESC
LIMIT 10;

# Estadísticas por recurso
SELECT 
    resource_type,
    COUNT(*) as total,
    AVG(predicted_value) as avg_prediction,
    SUM(CASE WHEN will_violate = 1 THEN 1 ELSE 0 END) as violations
FROM forecast_runs
GROUP BY resource_type;
```

#### Script Python para Consulta:
```python
import sqlite3

conn = sqlite3.connect('/app/forecast.db')
cursor = conn.cursor()

# Últimas predicciones
cursor.execute("""
    SELECT * FROM forecast_runs 
    ORDER BY timestamp DESC 
    LIMIT 5
""")
for row in cursor.fetchall():
    print(row)

conn.close()
```

---

### **Opción 3: Crear una Interfaz Web (Por Implementar)**

Para visualizar el histórico en el frontend, necesitarías:

#### Frontend (React):
```typescript
// En src/components/ForecastHistory.tsx
import { useState, useEffect } from 'react';

interface Forecast {
  id: number;
  resource_type: string;
  predicted_value: number;
  timestamp: string;
  will_violate: boolean;
}

export function ForecastHistory() {
  const [forecasts, setForecasts] = useState<Forecast[]>([]);

  useEffect(() => {
    fetch('http://localhost:8002/forecasts/?limit=20')
      .then(res => res.json())
      .then(data => setForecasts(data));
  }, []);

  return (
    <div className="forecast-history">
      <h2>Histórico de Predicciones</h2>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Recurso</th>
            <th>Predicción</th>
            <th>Fecha</th>
            <th>Estado</th>
          </tr>
        </thead>
        <tbody>
          {forecasts.map(f => (
            <tr key={f.id}>
              <td>{f.id}</td>
              <td>{f.resource_type}</td>
              <td>{f.predicted_value.toFixed(2)}%</td>
              <td>{new Date(f.timestamp).toLocaleString()}</td>
              <td>{f.will_violate ? '⚠️ Violación' : '✅ OK'}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

---

## 📈 Estructura de la Base de Datos

### Tabla: `forecast_runs`
```sql
CREATE TABLE forecast_runs (
    id INTEGER PRIMARY KEY,
    resource_type TEXT NOT NULL,      -- 'cpu', 'memory', 'health_score'
    horizon_hours INTEGER NOT NULL,   -- Horizonte de predicción
    current_value REAL NOT NULL,      -- Valor actual
    predicted_value REAL NOT NULL,    -- Valor predicho
    slo_threshold REAL,               -- Umbral de SLO
    will_violate BOOLEAN,             -- ¿Violará el SLO?
    time_to_violation_minutes INTEGER, -- Tiempo hasta violación
    model_version TEXT,               -- Versión del modelo
    is_mock BOOLEAN,                  -- ¿Datos sintéticos?
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    raw_response TEXT,                -- JSON completo del CTS Model
    forecast_metadata TEXT            -- Metadata adicional
);
```

### Tabla: `forecast_data`
```sql
CREATE TABLE forecast_data (
    id INTEGER PRIMARY KEY,
    forecast_run_id INTEGER,          -- FK a forecast_runs
    time_offset_minutes INTEGER,      -- Offset desde ahora
    predicted_value REAL,             -- Valor predicho en ese momento
    quantile_10 REAL,                 -- Percentil 10%
    quantile_50 REAL,                 -- Percentil 50% (mediana)
    quantile_90 REAL,                 -- Percentil 90%
    FOREIGN KEY (forecast_run_id) REFERENCES forecast_runs(id)
);
```

### Tabla: `anomaly_detection_runs`
```sql
CREATE TABLE anomaly_detection_runs (
    id INTEGER PRIMARY KEY,
    resource_type TEXT NOT NULL,
    detection_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_anomalies INTEGER,
    anomaly_threshold REAL,
    model_version TEXT,
    is_mock BOOLEAN,
    detection_metadata TEXT
);
```

### Tabla: `anomaly_data`
```sql
CREATE TABLE anomaly_data (
    id INTEGER PRIMARY KEY,
    detection_run_id INTEGER,
    time_offset_minutes INTEGER,
    value REAL,
    anomaly_score REAL,
    is_anomaly BOOLEAN,
    FOREIGN KEY (detection_run_id) REFERENCES anomaly_detection_runs(id)
);
```

---

## 🔍 Consultas Útiles

### Total de predicciones por tipo:
```sql
SELECT resource_type, COUNT(*) 
FROM forecast_runs 
GROUP BY resource_type;
```

### Predicciones con violación de SLO:
```sql
SELECT * 
FROM forecast_runs 
WHERE will_violate = 1 
ORDER BY timestamp DESC;
```

### Precisión del modelo (si tienes métricas):
```sql
SELECT 
    resource_type,
    AVG(mae) as avg_error,
    AVG(accuracy_percentage) as avg_accuracy
FROM accuracy_metrics
GROUP BY resource_type;
```

### Predicciones de las últimas 24 horas:
```sql
SELECT * 
FROM forecast_runs 
WHERE timestamp >= datetime('now', '-1 day')
ORDER BY timestamp DESC;
```

---

## 📊 Ejemplo de Dashboard con Grafana (Futuro)

Si quieres visualizar el histórico con Grafana:

1. **Exponer SQLite con datasource plugin**:
   ```yaml
   # docker-compose.yml
   grafana:
     image: grafana/grafana:latest
     ports:
       - "3002:3000"
     volumes:
       - ./app/forecast.db:/var/lib/grafana/forecast.db
   ```

2. **Instalar SQLite plugin** en Grafana

3. **Crear dashboards** con queries automáticas

---

## 🚀 Siguiente Paso Recomendado

**Crea una página en el frontend** para visualizar el histórico:

```bash
# En Cisco_MCP_Agent_APP/frontend/src/components/
touch ForecastHistory.tsx
```

**Integra el componente en App.tsx**:
```typescript
import { ForecastHistory } from './components/ForecastHistory';

// En tu App.tsx, agrega un botón/tab para ver histórico
<button onClick={() => setShowHistory(!showHistory)}>
  📊 Ver Histórico
</button>
{showHistory && <ForecastHistory />}
```

---

## 📝 Resumen

| Método | Complejidad | Estado | Uso Recomendado |
|--------|-------------|--------|-----------------|
| **API REST** | ✅ Fácil | Implementado | Desarrollo/Scripts |
| **SQLite directo** | 🟡 Medio | Implementado | Debugging/Admin |
| **Frontend React** | 🟡 Medio | Por implementar | Usuarios finales |
| **Grafana** | 🔴 Alto | No implementado | Monitoreo empresarial |

**Para visualizar ahora mismo**: Usa los **API REST endpoints** con `curl` o Postman.

**Para producción**: Implementa el **componente React** en el frontend.











