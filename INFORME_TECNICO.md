## LABORATORIO 1 – Ronald Puruncajas

Nombre: Ronald Josué Puruncajas González  
Carrera: Tecnologías de la Información  
Asignatura: Modelado Avanzado de Base de Datos  
Docente: Ing. Paulo Galarza, Mgtr.  
NRC: 30765  

## 1. Introducción

En el desarrollo moderno de software, la elección del modelo de base de datos define la estructura y el rendimiento del sistema.  
Mientras que los modelos relacionales (SQL) priorizan la integridad y la normalización, los modelos NoSQL (MongoDB) destacan por su flexibilidad, escalabilidad horizontal y eficiencia de lectura.  

Este laboratorio tiene como objetivo aplicar los fundamentos del modelo NoSQL, realizando la migración conceptual de un sistema de gestión de inventarios TechStore hacia una base de datos orientada a documentos, aplicando el caso temático de cartas, donde cada carta posee atributos heterogéneos.

## 2. Objetivos

- Analizar un caso de estudio y justificar la elección de una base de datos NoSQL (MongoDB) frente a una solución SQL. 
- Diseñar un modelo de datos conceptual (esquema JSON) para una colección en MongoDB, aplicando características como el anidamiento de documentos.
- Implementar la solución diseñada en un entorno MongoDB (local o Atlas). 
- Ejecutar operaciones fundamentales de tratamiento de datos (Inserción, Lectura y Actualización) utilizando la sintaxis de mongosh en archivos .mongodb.

## 3. Análisis comparativo SQL vs NoSQL

| Criterio | Solución Relacional | Solución NoSQL | Justificación para TechStore |
|-----------|--------------------|----------------|-------------------------------|
| Flexibilidad de esquema | Rígido, requiere `ALTER TABLE` | Flexible (documentos JSON/BSON) | Las cartas tienen atributos distintos (monstruos, trampas, mágicas). MongoDB permite almacenarlas sin redefinir tablas. |
| Modelo de datos | Tablas normalizadas (productos, especificaciones) | Colección con documentos anidados | Permite agrupar toda la información en un solo documento, eliminando la necesidad de JOINs. |
| Consultas de datos | JOINs entre varias tablas | Consultas directas sobre una colección | Mejora el rendimiento de lectura y reduce la complejidad de las consultas. |
| Escalabilidad | Escalado vertical limitado | Escalado horizontal nativo | Ideal para colecciones grandes o catálogos en expansión. |
| Integridad | Alta, mediante restricciones | Configurable mediante validaciones JSON Schema | Permite balancear flexibilidad e integridad según el caso de uso. |

## 4. Diseño del modelo relacional (DER)

### Descripción conceptual

El modelo relacional del caso TechStore representa la estructura de datos en un sistema SQL tradicional, donde las entidades están normalizadas y relacionadas entre sí.

Entidades principales:
- Clientes: contiene los datos de cada cliente.
- Factura: registra las compras realizadas por los clientes.
- Carrito: agrupa los productos seleccionados antes de la compra.
- Productos: almacena los datos de cada carta o artículo.
- Proveedores: representan las fuentes de distribución de los productos.

Relaciones clave:
- Un cliente realiza una o más facturas.  
- Cada cliente tiene un carrito.  
- Un carrito contiene uno o varios productos.  
- Los productos pueden ser distribuidos por varios proveedores.

### Diagrama Entidad-Relación

A continuación, se muestra el diagrama DER diseñado para el modelo relacional:

![Modelo Relacional](Imagenes/modelo_relacional.png)

## 5. Diseño del modelo NoSQL (MongoDB)

Cada producto se representa como un documento JSON que incluye los datos principales y un subdocumento llamado especificaciones con detalles únicos por tipo de carta.

```json
{
  "_id": "ObjectId()",
  "nombre": "Mago Oscuro",
  "sku": "YG-001",
  "precio": 12.99,
  "stock": 30,
  "tipo_producto": "Carta Mágica",
  "fecha_creacion": ISODate("2025-10-28T00:00:00Z"),
  "especificaciones": {
    "tipo": "Monstruo",
    "atributo": "Oscuridad",
    "nivel": 7,
    "ataque": 2500,
    "defensa": 2100,
    "rareza": "Ultra Rara"
  }
}

```

### 6. Resultados de la Ejecución. 
### Creacion del proyecto 

![DATOS](Imagenes/creacion_bdd.png) 

### Inserción de Datos 

![DATOS](Imagenes/insertar_datos.png) 

### Lectura de Datos 

![DATOS](Imagenes/mostrar_todos_datos.png) 

![DATOS](Imagenes/mostrar_datos_carta_monstruo.png) 

![DATOS](Imagenes/mostrar_productos_stock_precio.png) 

![DATOS](Imagenes/mostrar_datos_nombre_precio_stock.png) 

### Actualización de Datos 

![DATOS](Imagenes/actualizar_datos_reducir_stock.png) 

![DATOS](Imagenes/subir_precio_fecharevision.png)

## 7. Análisis Reflexivo

Pregunta 1: La principal ventaja de utilizar un modelo de documentos en MongoDB es la eliminación de la dependencia entre tablas y la reducción de consultas complejas. En el modelo relacional, se requieren múltiples operaciones JOIN entre las entidades productos y especificaciones. En contraste, MongoDB almacena toda la información relevante en un único documento, lo que simplifica las consultas, mejora el rendimiento y proporciona mayor flexibilidad para gestionar cartas con diferentes atributos.

Pregunta 2: El anidamiento del campo especificaciones facilita la gestión de datos heterogéneos, ya que permite que cada carta posea un conjunto específico de atributos. Por ejemplo, una carta de tipo Monstruo puede incluir los campos ataque y defensa, mientras que una carta de tipo Mágica requiere únicamente el campo efecto. De este modo, MongoDB gestiona estructuras de datos variables sin modificar el esquema general de la base de datos.

Pregunta 3: La falta de control sobre la flexibilidad del esquema puede generar documentos inconsistentes, errores de escritura en los campos o ausencia de datos obligatorios. Estas inconsistencias dificultan la ejecución de consultas, provocan errores de integridad lógica y afectan negativamente la calidad del sistema. Por lo tanto, resulta fundamental definir validaciones y tipos de datos adecuados.

Pregunta 4: Para profesionalizar la base de datos, se recomienda implementar validación mediante JSON Schema, crear índices en campos clave como el identificador de producto (SKU), establecer validadores de estructura en la colección y registrar los cambios junto con la fecha y el usuario responsable. Estas medidas garantizan la integridad, el rendimiento y la trazabilidad en el entorno de producción.


