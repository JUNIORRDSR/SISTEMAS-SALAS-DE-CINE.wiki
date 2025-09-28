# 📋 Documentación - CRUD de Clientes

## 🔄 Registro de Cambios Implementados

### Funcionalidad: Sistema CRUD para Gestión de Clientes
**Desarrollador:** JUNIORRDSR  
**Fecha de Implementación:** Septiembre 2025  
**Branch:** branch-jorge  

---

## 📝 Descripción de los Cambios

Se implementó un sistema completo de **CRUD (Create, Read, Update, Delete)** para la gestión de clientes del sistema de salas de cine. Esta implementación incluye:

- **Backend API REST** con 4 endpoints principales
- **Controlador específico** para lógica de negocio de clientes
- **Rutas definidas** con Express Router
- **Conexión directa a MySQL** usando mysql2
- **Validación básica** de datos de entrada

---

## 🎯 Archivos Creados/Modificados

### 1. **Backend Controller** 
**Archivo:** `backend/src/controllers/clientes_controller.js`

**Funciones implementadas:**
- `getAllClientes()` - Obtiene todos los clientes
- `createCliente()` - Crea un nuevo cliente
- `updateCliente()` - Actualiza un cliente existente
- `deleteCliente()` - Elimina un cliente

**Características técnicas:**
- Conexión MySQL con variables de entorno
- Manejo de errores con try-catch implícito
- Validación de ID numérico
- Respuestas HTTP apropiadas (200, 201, 400, 500)
- Logging de operaciones en consola

### 2. **Routes Definition**
**Archivo:** `backend/src/routes/clientes_route.js`

**Rutas definidas:**
- `GET /` - Lista todos los clientes
- `POST /` - Crea nuevo cliente
- `PUT /:id` - Actualiza cliente por ID
- `DELETE /:id` - Elimina cliente por ID

### 3. **Main Server Configuration**
**Archivo:** `app.js`

**Modificaciones:**
- Importación del módulo de rutas de clientes
- Configuración de middleware `express.json()`
- Registro de rutas bajo el prefijo `/clientes`
- Servidor corriendo en puerto 3000

---

## 🗄️ Estructura de Datos

### Tabla: Clientes
```sql
CREATE TABLE `Clientes` (
    `id_cliente` INTEGER AUTO_INCREMENT,
    `nombre` VARCHAR(100) NOT NULL,
    `email` VARCHAR(100) UNIQUE,
    `telefono` VARCHAR(20),
    `tipo` ENUM('NORMAL', 'VIP') DEFAULT 'NORMAL',
    `fecha_registro` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY(`id_cliente`)
);
```

### Campos del Cliente
- **id_cliente:** Identificador único (auto-incremental)
- **nombre:** Nombre completo (requerido, máx. 100 chars)
- **email:** Correo electrónico (único, máx. 100 chars)
- **telefono:** Número telefónico (opcional, máx. 20 chars)
- **tipo:** Tipo de cliente (NORMAL/VIP, default: NORMAL)
- **fecha_registro:** Timestamp automático de creación

---

## 🚀 API Endpoints Implementados

### Base URL: `http://localhost:3000/clientes`

#### 1. **GET /** - Obtener todos los clientes
```javascript
// Método: GET
// URL: /clientes
// Respuesta: Array de objetos cliente
// Código: 200 (éxito) | 500 (error)
```

**Ejemplo de respuesta:**
```json
[
    {
        "id_cliente": 1,
        "nombre": "Jorge",
        "email": "jorge123@gmail.com", 
        "telefono": "123456",
        "tipo": "NORMAL",
        "fecha_registro": "2025-09-27T10:30:00.000Z"
    }
]
```

#### 2. **POST /** - Crear nuevo cliente
```javascript
// Método: POST
// URL: /clientes
// Body: JSON con datos del cliente
// Respuesta: Objeto cliente creado con ID
// Código: 201 (creado) | 500 (error)
```

**Body requerido:**
```json
{
    "nombre": "Nombre Cliente",
    "email": "cliente@email.com",
    "telefono": "1234567890", 
    "tipo": "NORMAL"
}
```

#### 3. **PUT /:id** - Actualizar cliente
```javascript
// Método: PUT
// URL: /clientes/{id}
// Parámetro: id del cliente
// Body: JSON con datos actualizados
// Respuesta: Objeto cliente actualizado
// Código: 200 (actualizado) | 400 (ID inválido) | 500 (error)
```

**Validaciones implementadas:**
- ID debe ser numérico válido
- Conversión automática con `parseFloat()`
- Validación `isNaN()` para IDs inválidos

#### 4. **DELETE /:id** - Eliminar cliente  
```javascript
// Método: DELETE
// URL: /clientes/{id}
// Parámetro: id del cliente
// Respuesta: Sin contenido
// Código: 204 (eliminado) | 400 (ID inválido) | 500 (error)
```

---

## 🔧 Detalles de Implementación

### Conexión a Base de Datos
```javascript
const conexion = mysql.createConnection({
    host: env.parsed['HOST_NAME'],
    database: env.parsed['MYSQL_DATABASE'],
    user: env.parsed['MYSQL_USER'],
    password: env.parsed['MYSQL_ROOT_PASSWORD']
});
```

**Variables de entorno requeridas:**
- `HOST_NAME` - Dirección del servidor MySQL
- `MYSQL_DATABASE` - Nombre de la base de datos
- `MYSQL_USER` - Usuario de MySQL
- `MYSQL_ROOT_PASSWORD` - Contraseña de MySQL

### Manejo de Errores
- **Errores de conexión:** Status 500 con mensaje descriptivo
- **IDs inválidos:** Status 400 con mensaje "ID inválido"
- **Errores SQL:** Logging en consola y respuesta de error genérica
- **Operaciones exitosas:** Logging de confirmación en consola

### Logging Implementado
- Consultas ejecutadas (comentado en código)
- Resultados de operaciones GET
- Confirmación de actualizaciones con datos
- Confirmación de eliminaciones con ID

---

## 🧪 Pruebas y Validación

### Comandos de Prueba

**Obtener todos los clientes:**
```bash
curl -X GET http://localhost:3000/clientes
```

**Crear nuevo cliente:**
```bash
curl -X POST http://localhost:3000/clientes \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Ana García","email":"ana@test.com","telefono":"555-0123","tipo":"VIP"}'
```

**Actualizar cliente existente:**
```bash
curl -X PUT http://localhost:3000/clientes/1 \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Jorge Actualizado","email":"jorge_nuevo@gmail.com","telefono":"999-8888","tipo":"VIP"}'
```

**Eliminar cliente:**
```bash
curl -X DELETE http://localhost:3000/clientes/1
```

### Casos de Prueba Validados
✅ **Creación exitosa** de cliente con todos los campos  
✅ **Lectura completa** de lista de clientes  
✅ **Actualización exitosa** con ID válido  
✅ **Eliminación exitosa** con ID válido  
✅ **Validación de ID inválido** en PUT y DELETE  
✅ **Manejo de errores** de conexión a base de datos  

---

## 📊 Funcionalidades del Sistema

### ✅ **Implementado**
- [x] Conexión a MySQL con dotenv
- [x] CRUD completo para clientes
- [x] Validación básica de IDs
- [x] Manejo de errores HTTP
- [x] Logging de operaciones
- [x] Estructura de respuestas JSON
- [x] Separación de responsabilidades (Controller/Routes)

### 🚧 **Pendiente de Implementar**
- [ ] Autenticación y autorización
- [ ] Validación de campos con middleware
- [ ] Paginación para GET masivo
- [ ] Filtros de búsqueda
- [ ] Validación de formato de email
- [ ] Validación de duplicados
- [ ] Transacciones de base de datos
- [ ] Tests unitarios

---

## 🔍 Código Clave Implementado

### getAllClientes Function
```javascript
const getAllClientes = (req, res) => {
    conexion.query('SELECT * FROM Clientes;', (error, results) => {
        if (error) {
            console.error('Error al obtener clientes:', error);
            res.status(500).send('Error al obtener clientes');
        } else {
            res.json(results);
            console.log(results);
        }
    });
}
```

### createCliente Function
```javascript
const createCliente = (req, res) => {
    const { nombre, email, telefono, tipo } = req.body;
    conexion.query('INSERT INTO Clientes (nombre, email, telefono, tipo) VALUES (?, ?, ?, ?)', 
        [nombre, email, telefono, tipo], (error, results) => {
        if (error) {
            console.error('Error al crear cliente:', error);
            res.status(500).send('Error al crear cliente');
        } else {
            res.status(201).json({ id: results.insertId, nombre, email, telefono, tipo });
        }
    });
}
```

### ID Validation Pattern
```javascript
const id_parse = parseFloat(id);
if (isNaN(id_parse)) {
    console.error('ID inválido:', id);
    return res.status(400).send('ID inválido');
}
```

---

## 📈 Impacto y Beneficios

### **Beneficios Técnicos**
- **Separación de responsabilidades:** Controller y Routes separados
- **Reutilización:** Funciones modulares exportables
- **Escalabilidad:** Estructura preparada para más módulos
- **Mantenibilidad:** Código organizado y documentado

### **Beneficios de Negocio**
- **Gestión centralizada** de información de clientes
- **Base sólida** para sistema de ventas futuro
- **Diferenciación** entre clientes NORMAL y VIP
- **Trazabilidad** con fecha de registro automática

---

## 🚀 Próximos Pasos Recomendados

1. **Implementar middleware de validación** para entrada de datos
2. **Agregar autenticación JWT** para seguridad
3. **Crear módulos similares** para Usuarios, Películas, Salas
4. **Desarrollar frontend** para interfaz visual
5. **Implementar sistema de logs** más robusto
6. **Agregar tests unitarios** y de integración

---

**Última actualización:** 27 de Septiembre 2025  
**Status:** ✅ Funcional y operativo
