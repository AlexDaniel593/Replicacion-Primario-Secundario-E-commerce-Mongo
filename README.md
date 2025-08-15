# 🚀 MongoDB Replicación: Brazilian E-Commerce Dataset

## 📋 Descripción del Proyecto

Este proyecto implementa una **replicación Primario-Secundario en MongoDB** utilizando el dataset de Brazilian E-Commerce de Kaggle. Incluye un proceso completo de **EDA + ETL + Carga + 15 Consultas CRUD** diseñado para demostrar las ventajas de NoSQL sobre bases de datos relacionales tradicionales.

### 🎯 Objetivos del Taller

1. **Implementar replicación Primario-Secundario** en MongoDB con 3 nodos
2. **Procesar dataset real** de e-commerce brasileño (100K+ órdenes)
3. **Diseñar estructura NoSQL** optimizada para consultas complejas
4. **Ejecutar 15 consultas CRUD** específicas del taller
5. **Demostrar ventajas de MongoDB** vs SQL tradicional
6. **Validar alta disponibilidad** y tolerancia a fallos

## 📊 Dataset: Brazilian E-Commerce by Olist

- **Período**: 2016-2018
- **Registros**: ~100K órdenes, 33K productos, 75K clientes, 3K vendedores
- **Archivos**: 9 CSVs con información completa de e-commerce
- **Fuente**: [Kaggle Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## 📁 Estructura del Proyecto

```
MongoDB_Replicacion_Proyecto/
├── 📁 data/
│   ├── raw/                          # 📥 Datos originales CSV
│   └── processed/                    # 🔄 Datos procesados + reportes JSON
├── 📁 notebooks/                     # 📓 Jupyter Notebooks
│   ├── G1_EDA_ETL_CRUD_CONSULTAS.ipynb
├── 📁 docker/
│   ├── docker-compose.yml            # 🐳 MongoDB replica set
│   └── initReplica.js                # Script inicialización
├── requirements.txt                  # 📦 Dependencias Python
└── README.md                         # 📖 Esta documentación
```

## 🚀 Instalación Rápida

### Prerrequisitos

- **Python 3.8+** con pip
- **Docker & Docker Compose** 
- **Git** (opcional)
- **8GB RAM** recomendado para MongoDB
- **Puertos disponibles**: 27020, 27021, 27022

### 1. 📥 Descargar Proyecto

```bash
# Opción A: Clonar repositorio
git clone https://github.com/AlexDaniel593/Replicacion-Primario-Secundario-E-commerce-Mongo.git

cd MongoDB_Replicacion_Proyecto

# Opción B: Descargar ZIP y extraer
```

### 2. 📦 Instalar Dependencias

```bash
# Instalar bibliotecas Python
pip install -r requirements.txt

# Verificar instalación
python -c "import pandas, pymongo, matplotlib; print('✅ Dependencias OK')"
```

### 3. 🐳 Iniciar MongoDB Replicación

```bash
# Navegar a carpeta docker
cd docker

# Iniciar replica set (3 nodos)
docker-compose up -d

# Verificar que los contenedores estén ejecutándose
docker-compose ps
```

**Salida esperada:**
```
      Name                    Command               State            Ports          
mongo-primary      docker-entrypoint.sh mongod ...   Up      0.0.0.0:27020->27017/tcp
mongo-secondary1   docker-entrypoint.sh mongod ...   Up      0.0.0.0:27021->27017/tcp  
mongo-secondary2   docker-entrypoint.sh mongod ...   Up      0.0.0.0:27022->27017/tcp
```

### 4. ⚙️ Inicializar Replica Set

```powershell
# Ejecutar script de inicialización
Get-Content .\initReplica.js | docker exec -i mongo-primary mongosh --quiet

# Verificar estado del replica set
docker exec mongo-primary mongosh --eval "rs.status()" | Select-String -Pattern "name|stateStr"
```

### 5. 🔄 Ejecutar Proceso Completo


#### Jupyter Notebooks 

```bash
# Iniciar Jupyter
jupyter notebook

# Abrir notebook
# 1. G1_EDA_ETL_CRUD_CONSULTAS
```

## 📊 Configuración MongoDB

### Conexiones de Red

| Nodo | Puerto | URI | Uso |
|------|--------|-----|-----|
| **Primario** | 27020 | `mongodb://localhost:27020/` | ✏️ Escrituras |
| **Secundario 1** | 27021 | `mongodb://localhost:27021/` | 👁️ Lecturas |
| **Secundario 2** | 27022 | `mongodb://localhost:27022/` | 👁️ Lecturas |

### Base de Datos y Colecciones

- **Base de datos**: `brazilian_ecommerce`
- **Colecciones**:
  - `orders` (99K docs) - Colección principal con documentos anidados
  - `products` (33K docs) - Catálogo de productos
  - `customers` (75K docs) - Información de clientes
  - `sellers` (2K docs) - Datos de vendedores

## 🔍 Proceso Detallado

### 1. 📥 Descarga de Dataset


**Descarga 9 archivos CSV**:
- `olist_customers_dataset.csv` (99K registros)
- `olist_orders_dataset.csv` (99K registros) 
- `olist_order_items_dataset.csv` (112K registros)
- `olist_products_dataset.csv` (32K registros)
- `olist_sellers_dataset.csv` (3K registros)
- `olist_order_payments_dataset.csv` (103K registros)
- `olist_order_reviews_dataset.csv` (99K registros)
- `olist_geolocation_dataset.csv` (1M registros)
- `product_category_name_translation.csv` (71 registros)

### 2. 🔍 EDA (Análisis Exploratorio)

**Análisis desde perspectiva DBA/Software Engineer**:
- ✅ Calidad de datos (nulos, duplicados, outliers)
- ✅ Relaciones entre tablas y integridad referencial
- ✅ Distribuciones geográficas y temporales
- ✅ Patrones de negocio y insights
- ✅ Recomendaciones para ETL

**Genera**: `data/processed/eda_report.json`

### 3. 🔄 ETL (Extract, Transform, Load)

**Transformaciones principales**:
- 🧹 Eliminar duplicados en geolocalización (1M → 19K registros)
- ✅ Validar códigos postales brasileños
- 📅 Convertir fechas a formato ISO
- 🧮 Crear campos calculados (tiempo_entrega, valor_total, etc.)
- 🏷️ Normalizar categorías y nombres
- 🗺️ Crear dimensiones geográficas (regiones)
- 🔗 Agregar datasets relacionados

**Genera**: `data/processed/*.csv` + `etl_report.json`

### 4. 🏗️ Diseño NoSQL


**Diseño optimizado para MongoDB**:
- 📋 **orders**: Colección principal con documentos anidados (customer, items[], payments[], review)
- 📦 **products**: Catálogo normalizado
- 👥 **customers**: Información de clientes con geografía
- 🏪 **sellers**: Datos de vendedores

**Ventajas del diseño**:
- ❌ **Sin JOINs**: Datos relacionados en un solo documento
- ⚡ **Consultas rápidas**: Acceso directo a información completa
- 📈 **Escalable**: Fácil sharding por customer_id o fecha
- 🔧 **Flexible**: Esquema adaptable

### 5. 💾 Carga Optimizada

**Optimizaciones implementadas**:
- 🧹 **Limpieza automática**: Elimina datos previos
- 📦 **Lotes grandes**: 5K documentos por operación
- 🔍 **Índices diferidos**: Creados después de carga
- 🔌 **Conexión directa**: Al nodo primario
- ⚡ **Performance**: 287 docs/seg promedio

**Resultado**: 209,906 documentos cargados exitosamente

### 6. CRUD

### 7. 📝 15 Consultas CRUD
## 🎓 Consultas CRUD Implementadas

### 📖 Lecturas Básicas (1-5)
1. **Ventas por cliente** en últimos 3 meses
2. **Agregación por producto** con totales
3. **Análisis de stock** con tendencias temporales
4. **Lectura desde secundario** con consideraciones de consistencia
5. **Simulación de actualización** de precios

### ✏️ Actualizaciones/Eliminaciones (6-10)
6. **Actualizar email** de clientes VIP
7. **Actualizar precios** de productos populares
8. **Eliminar productos** sin stock ni ventas
9. **Eliminar ventas** bajo promedio por ciudad
10. **Eliminar clientes** con compras mínimas

### 📊 Agregaciones Complejas (11-15)
11. **Total ventas por cliente** con categorización
12. **Productos más vendidos** por trimestre
13. **Ventas por ciudad** con análisis geográfico
14. **Correlación precio-stock** con tendencias
15. **Top 5 productos** con optimizaciones avanzadas



## 📚 Recursos Adicionales

### Documentación
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [PyMongo Documentation](https://pymongo.readthedocs.io/)
- [Docker Compose Reference](https://docs.docker.com/compose/)

### Dataset Original
- [Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- [Olist GitHub Repository](https://github.com/olist/work-at-olist-data)

## 📈 Resultados y Performance

### 🏆 MongoDB vs SQL Tradicional

| Métrica | MongoDB | SQL Tradicional | Mejora |
|---------|---------|-----------------|--------|
| **Lecturas simples** | < 50ms | < 100ms | **2x más rápido** |
| **Agregaciones complejas** | < 500ms | > 2000ms | **4x más rápido** |
| **Consultas con JOINs** | N/A (sin JOINs) | > 5000ms | **10x+ más rápido** |
| **Carga masiva** | 287 docs/seg | ~50 rows/seg | **5x más rápido** |

### 📊 Estadísticas del Proyecto

- **Total documentos**: 209,906
- **Tiempo de carga**: ~730 segundos
- **Velocidad promedio**: 287 documentos/segundo
- **Tamaño BD**: ~222 MB
- **Índices creados**: 15 (simples y compuestos)
