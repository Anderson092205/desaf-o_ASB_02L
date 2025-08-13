#  🏨 LuxuryStays

Sistema de registros para la cadena hotelera de lujo **LuxuryStays**, diseñada para modernizar la gestión de reservas, clientes y habitaciones. El sistema incluye modelado UML, prototipo interactivo en Figma y una documentación detallada de como funciona el sistema.

---
## 🎯Objetivo de este proyecto

- Registrar reservas, clientes y habitaciones en tiempo real.
- Visualizar métricas claves (ocupación e ingresos).
- Generar reportes automatizados

---

## 🧠Diseño

- **Paleta cromática:** Azul corporativo `#7083B1` transmite confianza y profesionalismo.
- **Componentes reutilizables:** Botones einputs con variantes para estados interactivos
- **Flujo de reservas:** Formulario en una sola pantalla para reducir clicks y mejorar la experiencia.
- **Interacciones:** Transiciones suaves, feedback visual y navegación clara entre pantallas.
---


## 🧰 Herramientas Utilizadas

| Tipo       | Herramienta |
|------------|-------------|
| Diagramas  | draw.io     |
| Prototipo  | Figma       |
| Documentación | Markdown |
| Tipografía | Inter (16px)|
| Colores    | `#7083B1`, `#334E90`, `#F0F5FF` |

---

##  🗂️  Estructura del Proyecto
luxurystays/ 
├── README.md 
├── 📁 img/
│ ├── dashboard_figma.png 
│ ├── nueva_reserva_figma.png 
│ ├── confirmacion_reserva_figma.png 
│ ├── clientes_figma.png 
│ └── luxurystays_uml.png 

---

## 🖼️ Capturas del Prototipo

#### 📊 Dashboard Principal
![Dashboard](./img/home.jpg)  
Incluye gráfico de barras (placeholder) y 3 cards con métricas clave.

### 📝 Pantalla Nueva Reserva
![Nueva Reserva](./img/Reservas.jpg)  
Formulario con 4 campos, selector de fechas y botón flotante "Confirmar".

### ✅ Confirmación de la Reserva
![Confirmacion Reserva](./img/confirmacionReserva.jpg)
Incluye una confirmación y mensaje de agradecimiento por confiar en el hotel.

## 👤 Plantilla de Información por cliente
![Informacion cliente](./img/infoCliente.png)
Nombre del cliente y sus datos personales, agregando el número de habitación, ocupación y su documento de identificación.



### 👥 Lista de Clientes
![Clientes](./img/Clientes.png)  
Tabla con columnas, barra de búsqueda.

---

## 🔗 Diagrama UML

![Diagrama UML](./img/luxurystays_uml.png)  
Modelo entidad-relación con 3 entidades principales:

- **Cliente:** `id`, `nombre`, `email`, `teléfono`
- **Habitación:** `número`, `tipo`, `precio`
- **Reserva:** `id`, `fecha_inicio`, `fecha_fin`, `fk_cliente_id`, `fk_habitacion_numero`.

Relaciones 1:N verificables entre Cliente → Reserva y Habitación → Reserva. 

---

## 🔗 Recursos del proyecto

- 🎨 [Prototipo_en _Figma](https://www.figma.com/design/zyAgz5mqbenEyDOrRtrVVi/LuxuryStays?node-id=7-8&t=fQu6a1n8AO71BLdY-1):       Diseño visual, componentes y animaciones.
- 📊 [Dashboard_interactivo](https://www.figma.com/proto/zyAgz5mqbenEyDOrRtrVVi/LuxuryStays?node-id=7-9&p=f&t=un1zNqSLxT6YRIGy-0&scaling=min-zoom&content-scaling=fixed&page-id=7%3A8):  Vista funcional de como interactua el sistema.
- 🟧 [luxurystays_uml_Draw.io](https://drive.google.com/file/d/1aeLJxrQsOwdX5_46W0b9fEak8AsHyJ4P/view?usp=sharing):  Diseño del Diagrama UML
---



## 👤 Desarrolladores

Creado por **Anderson Morán, Kevin Aguilar y Edwin Leiva**  
Técnico en Ingeniería en Computación. 
