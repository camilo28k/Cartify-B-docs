# 3. Casos de Uso

## 3.1 ¿Qué es un caso de uso?

Un caso de uso describe las interacciones entre un actor y el sistema para alcanzar un objetivo específico.

Permite comprender el comportamiento del sistema, los flujos principales de operación, las reglas de negocio involucradas y las posibles excepciones que pueden ocurrir durante la ejecución de una funcionalidad.

Los casos de uso sirven como puente entre los requisitos funcionales y la implementación del sistema, facilitando el análisis, diseño, desarrollo y validación de las funcionalidades definidas para la plataforma.

En Cartify B, los casos de uso representan las acciones que pueden realizar los actores principales del sistema (Cliente y Administrador) para interactuar con las funcionalidades relacionadas con autenticación, gestión de categorías, productos, carrito de compras, pedidos y pagos.

---

## 3.2 Especificación de Casos de Uso
## UC-01: Registrar cuenta

| Campo | Descripción |
|---------|---------|
| ID | UC-01 |
| Nombre | Registrar cuenta |
| Actor primario | Cliente |
| Interesados | Cliente, Administrador |
| Precondiciones | El usuario no debe estar registrado previamente |
| Postcondiciones (éxito) | Usuario registrado correctamente en el sistema |
| Postcondiciones (fallo) | Se muestra un mensaje de error indicando la causa |

### Flujo principal

1. El usuario accede al formulario de registro.
2. Ingresa nombres, apellidos, correo electrónico y contraseña.
3. El sistema valida los datos ingresados.
4. El sistema verifica que el correo no exista previamente.
5. El sistema registra el usuario con rol CUSTOMER.
6. El sistema confirma el registro exitoso.

### Extensiones

- Correo ya registrado → mostrar mensaje de error.
- Campos obligatorios vacíos → solicitar corrección.
- Contraseña inválida → mostrar validación.

### Reglas de negocio

- El correo electrónico debe ser único.
- La contraseña debe cumplir las políticas de seguridad definidas.

### RF/RNF relacionados

- RF-01
- RNF-P02

## UC-02: Iniciar sesión

| Campo | Descripción |
|---------|---------|
| ID | UC-02 |
| Nombre | Iniciar sesión |
| Actor primario | Cliente, Administrador |
| Interesados | Usuario |
| Precondiciones | Usuario registrado |
| Postcondiciones (éxito) | Sesión iniciada correctamente |
| Postcondiciones (fallo) | Se muestra mensaje de error |

### Flujo principal

1. El usuario accede al formulario de inicio de sesión.
2. Ingresa correo electrónico y contraseña.
3. El sistema valida las credenciales.
4. El sistema genera un token JWT.
5. El usuario accede a las funcionalidades correspondientes a su rol.

### Extensiones

- Credenciales inválidas → mostrar mensaje de error.
- Usuario inexistente → mostrar mensaje de error.

### Reglas de negocio

- Solo usuarios registrados pueden iniciar sesión.
- El acceso depende del rol asignado.

### RF/RNF relacionados

- RF-02
- RF-03
- RNF-P02

## UC-03: Crear categoría

| Campo | Descripción |
|---------|---------|
| ID | UC-03 |
| Nombre | Crear categoría |
| Actor primario | Administrador |
| Interesados | Administrador |
| Precondiciones | Administrador autenticado |
| Postcondiciones (éxito) | Categoría registrada correctamente |
| Postcondiciones (fallo) | La categoría no se registra |

### Flujo principal

1. El administrador accede al módulo de categorías.
2. Selecciona "Crear categoría".
3. Ingresa nombre y descripción.
4. El sistema valida la información.
5. El sistema registra la categoría.

### Extensiones

- Nombre duplicado → mostrar mensaje de error.
- Campos obligatorios vacíos → mostrar validación.

### Reglas de negocio

- El nombre de la categoría debe ser único.

### RF/RNF relacionados

- RF-04
- RNF-P01

## UC-04: Editar categoría

| Campo | Descripción |
|---------|---------|
| ID | UC-04 |
| Nombre | Editar categoría |
| Actor primario | Administrador |
| Interesados | Administrador |
| Precondiciones | Administrador autenticado y categoría existente |
| Postcondiciones (éxito) | Categoría actualizada correctamente |
| Postcondiciones (fallo) | Los cambios no son guardados |

### Flujo principal

1. El administrador accede al módulo de categorías.
2. Selecciona una categoría existente.
3. Presiona la opción "Editar".
4. Modifica el nombre y/o descripción.
5. El sistema valida la información.
6. El sistema actualiza la categoría.

### Extensiones

- Categoría inexistente → mostrar mensaje de error.
- Nombre duplicado → mostrar mensaje de error.
- Campos obligatorios vacíos → mostrar validación.

### Reglas de negocio

- El nombre de la categoría debe ser único.
- Solo usuarios con rol ADMIN pueden editar categorías.

### RF/RNF relacionados

- RF-05
- RNF-P01

## UC-05: Eliminar categoría

| Campo | Descripción |
|---------|---------|
| ID | UC-05 |
| Nombre | Eliminar categoría |
| Actor primario | Administrador |
| Interesados | Administrador |
| Precondiciones | Administrador autenticado y categoría existente |
| Postcondiciones (éxito) | Categoría eliminada correctamente |
| Postcondiciones (fallo) | La categoría no puede eliminarse |

### Flujo principal

1. El administrador accede al módulo de categorías.
2. Selecciona una categoría existente.
3. Presiona la opción "Eliminar".
4. El sistema solicita confirmación.
5. El administrador confirma la operación.
6. El sistema elimina la categoría.

### Extensiones

- La categoría tiene productos asociados → mostrar mensaje de error.
- Categoría inexistente → mostrar mensaje de error.
- El administrador cancela la operación → no se realizan cambios.

### Reglas de negocio

- No se puede eliminar una categoría que tenga productos asociados.
- Solo usuarios con rol ADMIN pueden eliminar categorías.

### RF/RNF relacionados

- RF-06
- RNF-P01

## UC-06: Crear producto

| Campo | Descripción |
|---------|---------|
| ID | UC-06 |
| Nombre | Crear producto |
| Actor primario | Administrador |
| Interesados | Cliente |
| Precondiciones | Administrador autenticado y categoría existente |
| Postcondiciones (éxito) | Producto creado y visible en el catálogo |
| Postcondiciones (fallo) | Producto no registrado |

### Flujo principal

1. El administrador accede al módulo de productos.
2. Selecciona "Crear producto".
3. Ingresa nombre, descripción, precio, stock, imagen y categoría.
4. El sistema valida la información ingresada.
5. El sistema registra el producto.
6. El producto queda disponible en el catálogo.

### Extensiones

- Categoría inexistente → mostrar error.
- Precio inválido → mostrar error.
- Stock inválido → mostrar error.
- Imagen inválida → mostrar error.

### Reglas de negocio

- Todo producto debe pertenecer a una categoría existente.
- El precio debe ser mayor que cero.
- El stock inicial debe ser igual o mayor que cero.

### RF/RNF relacionados

- RF-07
- RNF-P01


## UC-07: Editar producto

| Campo | Descripción |
|---------|---------|
| ID | UC-07 |
| Nombre | Editar producto |
| Actor primario | Administrador |
| Interesados | Cliente |
| Precondiciones | Administrador autenticado y producto existente |
| Postcondiciones (éxito) | Producto actualizado correctamente |
| Postcondiciones (fallo) | Los cambios no son guardados |

### Flujo principal

1. El administrador accede al módulo de productos.
2. Selecciona un producto existente.
3. Presiona la opción "Editar".
4. Modifica la información requerida.
5. El sistema valida los datos.
6. El sistema actualiza el producto.

### Extensiones

- Producto inexistente → mostrar mensaje de error.
- Precio inválido → mostrar mensaje de error.
- Stock inválido → mostrar mensaje de error.

### Reglas de negocio

- Todo producto debe pertenecer a una categoría existente.
- El precio debe ser mayor que cero.
- Solo usuarios con rol ADMIN pueden editar productos.

### RF/RNF relacionados

- RF-08
- RNF-P01

## UC-08: Eliminar producto

| Campo | Descripción |
|---------|---------|
| ID | UC-08 |
| Nombre | Eliminar producto |
| Actor primario | Administrador |
| Interesados | Cliente |
| Precondiciones | Administrador autenticado y producto existente |
| Postcondiciones (éxito) | Producto eliminado correctamente |
| Postcondiciones (fallo) | El producto no puede eliminarse |

### Flujo principal

1. El administrador accede al módulo de productos.
2. Selecciona un producto existente.
3. Presiona la opción "Eliminar".
4. El sistema solicita confirmación.
5. El administrador confirma la operación.
6. El sistema elimina el producto.

### Extensiones

- Producto inexistente → mostrar mensaje de error.
- El administrador cancela la operación → no se realizan cambios.

### Reglas de negocio

- Solo usuarios con rol ADMIN pueden eliminar productos.

### RF/RNF relacionados

- RF-09
- RNF-P01

## UC-09: Ver catálogo

| Campo | Descripción |
|---------|---------|
| ID | UC-09 |
| Nombre | Ver catálogo |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Existencia de productos registrados |
| Postcondiciones (éxito) | Catálogo mostrado correctamente |
| Postcondiciones (fallo) | Mensaje indicando que no existen productos disponibles |

### Flujo principal

1. El cliente accede al catálogo.
2. El sistema consulta los productos disponibles.
3. El sistema muestra los productos organizados por categorías.
4. El cliente navega por el catálogo.

### Extensiones

- No existen productos registrados → mostrar mensaje informativo.

### Reglas de negocio

- Solo se muestran productos disponibles.
- Los productos deben mostrarse agrupados por categorías.

### RF/RNF relacionados

- RF-10
- RNF-P03

## UC-10: Buscar productos

| Campo | Descripción |
|---------|---------|
| ID | UC-10 |
| Nombre | Buscar productos |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Existencia de productos registrados |
| Postcondiciones (éxito) | Lista de productos filtrada correctamente |
| Postcondiciones (fallo) | No se encuentran coincidencias |

### Flujo principal

1. El cliente accede al catálogo.
2. Ingresa un criterio de búsqueda.
3. Opcionalmente selecciona una categoría.
4. El sistema realiza la búsqueda.
5. El sistema muestra los resultados encontrados.

### Extensiones

- No existen coincidencias → mostrar mensaje informativo.
- Categoría sin productos → mostrar mensaje informativo.

### Reglas de negocio

- La búsqueda puede realizarse por nombre o categoría.
- Solo se muestran productos disponibles.

### RF/RNF relacionados

- RF-11
- RNF-P03

## UC-11: Ver detalle de producto

| Campo | Descripción |
|---------|---------|
| ID | UC-11 |
| Nombre | Ver detalle de producto |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Producto disponible en el catálogo |
| Postcondiciones (éxito) | Información completa del producto mostrada |
| Postcondiciones (fallo) | Producto no encontrado |

### Flujo principal

1. El cliente selecciona un producto.
2. El sistema consulta la información del producto.
3. El sistema muestra nombre, descripción, precio, categoría, stock e imagen.

### Extensiones

- Producto inexistente → mostrar mensaje de error.
- Producto eliminado → mostrar mensaje informativo.

### Reglas de negocio

- Solo se muestran productos activos.
- La información mostrada debe estar actualizada.

### RF/RNF relacionados

- RF-12
- RNF-P01

## UC-12: Agregar producto al carrito

| Campo | Descripción |
|---------|---------|
| ID | UC-12 |
| Nombre | Agregar producto al carrito |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Cliente autenticado y producto disponible |
| Postcondiciones (éxito) | Producto agregado al carrito |
| Postcondiciones (fallo) | Producto no agregado al carrito |

### Flujo principal

1. El cliente visualiza un producto.
2. Selecciona la cantidad deseada.
3. Presiona el botón "Agregar al carrito".
4. El sistema valida disponibilidad de stock.
5. El sistema agrega el producto al carrito.
6. El sistema actualiza el resumen del carrito.

### Extensiones

- Stock insuficiente → mostrar mensaje de error.
- Producto inexistente → mostrar mensaje de error.
- Usuario no autenticado → solicitar inicio de sesión.

### Reglas de negocio

- No se puede agregar una cantidad superior al stock disponible.
- El carrito pertenece a un único usuario.

### RF/RNF relacionados

- RF-13
- RNF-P01

## UC-13: Modificar carrito de compras

| Campo | Descripción |
|---------|---------|
| ID | UC-13 |
| Nombre | Modificar carrito de compras |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Cliente autenticado y carrito con productos |
| Postcondiciones (éxito) | Cantidades actualizadas correctamente |
| Postcondiciones (fallo) | No se realizan cambios en el carrito |

### Flujo principal

1. El cliente accede a su carrito de compras.
2. Selecciona un producto agregado previamente.
3. Modifica la cantidad deseada.
4. El sistema valida la disponibilidad de stock.
5. El sistema actualiza la cantidad del producto.
6. El sistema recalcula el total del carrito.

### Extensiones

- Stock insuficiente → mostrar mensaje de error.
- Cantidad inválida → mostrar mensaje de validación.
- Producto inexistente → mostrar mensaje de error.

### Reglas de negocio

- La cantidad no puede ser menor a uno.
- La cantidad no puede superar el stock disponible.

### RF/RNF relacionados

- RF-14
- RNF-P01

---

## UC-14: Eliminar producto del carrito

| Campo | Descripción |
|---------|---------|
| ID | UC-14 |
| Nombre | Eliminar producto del carrito |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Cliente autenticado y carrito con productos |
| Postcondiciones (éxito) | Producto eliminado correctamente del carrito |
| Postcondiciones (fallo) | El producto permanece en el carrito |

### Flujo principal

1. El cliente accede a su carrito de compras.
2. Selecciona el producto que desea eliminar.
3. Presiona la opción "Eliminar".
4. El sistema solicita confirmación.
5. El cliente confirma la operación.
6. El sistema elimina el producto del carrito.

### Extensiones

- Producto inexistente → mostrar mensaje de error.
- El usuario cancela la operación → no se realizan cambios.

### Reglas de negocio

- Solo el propietario del carrito puede modificar su contenido.

### RF/RNF relacionados

- RF-15
- RNF-P01

---

## UC-15: Generar pedido

| Campo | Descripción |
|---------|---------|
| ID | UC-15 |
| Nombre | Generar pedido |
| Actor primario | Cliente |
| Interesados | Cliente, Administrador |
| Precondiciones | Cliente autenticado y carrito con productos |
| Postcondiciones (éxito) | Pedido generado correctamente |
| Postcondiciones (fallo) | El pedido no es generado |

### Flujo principal

1. El cliente accede a su carrito de compras.
2. Revisa el resumen de la compra.
3. Selecciona la opción "Generar pedido".
4. El sistema valida la disponibilidad de los productos.
5. El sistema calcula el valor total de la compra.
6. El sistema crea un pedido con estado PENDING.
7. El sistema asocia el pedido al cliente.
8. El sistema confirma la creación del pedido.

### Extensiones

- Carrito vacío → mostrar mensaje de error.
- Stock insuficiente → mostrar mensaje de error.
- Error en la generación del pedido → mostrar mensaje de error.

### Reglas de negocio

- Solo pueden generarse pedidos a partir de un carrito con productos.
- Todo pedido debe estar asociado a un único cliente.
- El pedido inicia con estado PENDING.

### RF/RNF relacionados

- RF-16
- RNF-P04

---

## UC-16: Consultar historial de pedidos

| Campo | Descripción |
|---------|---------|
| ID | UC-16 |
| Nombre | Consultar historial de pedidos |
| Actor primario | Cliente |
| Interesados | Cliente |
| Precondiciones | Cliente autenticado |
| Postcondiciones (éxito) | Historial de pedidos mostrado correctamente |
| Postcondiciones (fallo) | No existen pedidos registrados |

### Flujo principal

1. El cliente accede al módulo de pedidos.
2. El sistema consulta los pedidos asociados al usuario.
3. El sistema muestra el historial de pedidos.
4. El cliente puede visualizar el detalle de cada pedido.

### Extensiones

- No existen pedidos registrados → mostrar mensaje informativo.

### Reglas de negocio

- Un cliente solo puede visualizar sus propios pedidos.

### RF/RNF relacionados

- RF-17
- RNF-P01

---

## UC-17: Registrar pago

| Campo | Descripción |
|---------|---------|
| ID | UC-17 |
| Nombre | Registrar pago |
| Actor primario | Cliente |
| Interesados | Cliente, Administrador |
| Precondiciones | Cliente autenticado y pedido existente |
| Postcondiciones (éxito) | Intento de pago registrado; el pedido queda en PAID solo si el pago es exitoso |
| Postcondiciones (fallo) | El intento queda en FAILED y el pedido conserva el estado PENDING |

### Flujo principal

1. El cliente selecciona un pedido pendiente de pago.
2. Selecciona el método de pago disponible.
3. El sistema valida la información suministrada.
4. El sistema crea un intento de pago asociado al pedido con estado PENDING.
5. El sistema procesa el intento y lo actualiza a estado SUCCESS o FAILED.
6. Si el pago es SUCCESS, el sistema actualiza automáticamente el pedido a estado PAID; si es FAILED, el pedido conserva el estado PENDING.
7. El sistema confirma el resultado del registro.

### Extensiones

- Pedido inexistente → mostrar mensaje de error.
- Pedido ya pagado → mostrar mensaje de advertencia.
- Pago rechazado → registrar el intento como FAILED y mostrar mensaje de error.
- Error técnico al persistir el intento → mostrar mensaje de error; no se modifica el pedido.

### Reglas de negocio

- Cada intento de pago debe estar asociado a un único pedido.
- Un pedido puede tener varios intentos de pago, pero no puede tener múltiples pagos exitosos.
- Un pago exitoso actualiza automáticamente el pedido a estado PAID.

### RF/RNF relacionados

- RF-18
- RNF-P01


## UC-18: Consultar pedidos

| Campo | Descripción |
|---------|---------|
| ID | UC-18 |
| Nombre | Consultar pedidos |
| Actor primario | Administrador |
| Interesados | Administrador |
| Precondiciones | Administrador autenticado |
| Postcondiciones (éxito) | Pedidos visualizados correctamente |
| Postcondiciones (fallo) | No se muestran pedidos |

### Flujo principal

1. El administrador accede al módulo de pedidos.
2. El sistema consulta los pedidos registrados.
3. El sistema muestra la lista de pedidos.
4. El administrador selecciona un pedido específico.
5. El sistema muestra el detalle del pedido, incluido el estado del pago asociado cuando exista.

### Extensiones

- No existen pedidos registrados → mostrar mensaje informativo.
- Pedido inexistente → mostrar mensaje de error.

### Reglas de negocio

- Solo usuarios con rol ADMIN pueden consultar todos los pedidos.
- Los pedidos deben mostrarse con su estado actual.

### RF/RNF relacionados

- RF-19
- RNF-P01

---

## UC-19: Actualizar estado de pedido

| Campo | Descripción |
|---------|---------|
| ID | UC-19 |
| Nombre | Actualizar estado de pedido |
| Actor primario | Administrador |
| Interesados | Administrador, Cliente |
| Precondiciones | Administrador autenticado y pedido existente |
| Postcondiciones (éxito) | Estado del pedido actualizado correctamente |
| Postcondiciones (fallo) | El estado no es actualizado |

### Flujo principal

1. El administrador accede al módulo de pedidos.
2. Selecciona un pedido existente.
3. Selecciona la opción "Actualizar estado".
4. Elige el nuevo estado del pedido.
5. El sistema valida la transición de estado.
6. El sistema actualiza el pedido.
7. El sistema confirma la actualización.

### Extensiones

- Pedido inexistente → mostrar mensaje de error.
- Transición inválida (por ejemplo, marcar manualmente un pedido como PAID) → mostrar mensaje de error.
- Error durante la actualización → mostrar mensaje de error.

### Reglas de negocio

- Solo usuarios con rol ADMIN pueden actualizar estados de pedidos.
- Los estados posibles son: PENDING, PAID y CANCELLED.
- La transición PENDING → PAID se realiza automáticamente tras un pago exitoso; el administrador solo puede cambiar PENDING → CANCELLED.
- Todo cambio de estado debe quedar registrado en el sistema.

### RF/RNF relacionados

- RF-20
- RNF-P01

    ## 3.3 Diagrama de casos de uso (PlantUML)

    El siguiente diagrama representa gráficamente las interacciones entre los actores principales de la plataforma Cartify B (Cliente y Administrador) y los casos de uso definidos en el sistema.

    Los casos de uso se encuentran agrupados por módulos funcionales, permitiendo visualizar de forma clara las responsabilidades de cada actor y las funcionalidades disponibles dentro de la plataforma.

    ![Diagrama de Casos de Uso de Cartify B](../Imagenes/Casos_de_Uso.png)

    **Figura 3.** Diagrama de casos de uso de la plataforma Cartify B, mostrando la interacción de los actores Cliente y Administrador con los módulos de autenticación, categorías, productos, carrito de compras, pedidos y pagos.

    ## 3.4 Diagramas de actividad de las UC (Opcional)

    Los siguientes diagramas de actividad representan gráficamente el flujo de ejecución de los casos de uso más relevantes de la plataforma Cartify B.

    Los diagramas permiten visualizar las decisiones, validaciones y acciones realizadas por los actores y el sistema durante la ejecución de cada funcionalidad.

    ### UC-01: Registrar cuenta
    ![Diagrama de UC-01](../Imagenes/UC-01.png)

    ### UC-02 Iniciar sesión
    ![Diagrama de UC-02](../Imagenes/UC-02.png)

    ### UC-03 Crear categoría
    ![Diagrama de UC-03](../Imagenes/UC-03.png)

    ### UC-04: Editar categoría
    ![Diagrama de UC-04](../Imagenes/UC-04.png)

    ### UC-05: Eliminar categoría
    ![Diagrama de UC-05](../Imagenes/UC-05.png)

    ### UC-06 Crear producto
    ![Diagrama de UC-06](../Imagenes/UC-06.png)

    ### UC-07: Editar producto
    ![Diagrama de UC-07](../Imagenes/UC-07.png)

    ### UC-08: Eliminar producto
    ![Diagrama de UC-08](../Imagenes/UC-08.png)

    ### UC-09: Ver catálogo
    ![Diagrama de UC-09](../Imagenes/UC-09.png)

    ### UC-10: Buscar productos
    ![Diagrama de UC-10](../Imagenes/UC-10.png)

    ### UC-11: Ver detalle de producto
    ![Diagrama de UC-11](../Imagenes/UC-11.png)
