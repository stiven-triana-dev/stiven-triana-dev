# ¡Hola! Soy Stiven 👋

**Estudiante de Ingeniería de Sistemas** (6.º semestre, UNISANGIL) · San Gil, Colombia

Busco mi primera oportunidad como desarrollador junior, de backend, full stack o QA. Me gusta construir aplicaciones completas y publicarlas en línea, entender cómo se conectan el frontend, el backend y la base de datos, y escribir código con pruebas que otra persona pueda mantener. En los README de cada proyecto cuento lo que aprendí, lo que falló y cómo lo resolví.

🌐 **Portafolio:** [stiven-triana-dev.github.io](https://stiven-triana-dev.github.io)

---

### ✦ Proyectos

#### 🎓 [UniGest — Sistema de gestión académica](https://unigest-d9zx.onrender.com)

Aplicación web con tres espacios (administración, docentes y estudiantes) para manejar matrículas, grupos, evaluaciones, calificaciones y boletines. Usa Spring Security con roles, BCrypt y CSRF; PostgreSQL con migraciones Flyway; 101 pruebas con JUnit, Mockito y MockMvc en GitHub Actions; y está publicada con Docker en Render, con la API documentada en Swagger.

**Java 21 · Spring Boot · Spring Data JPA · PostgreSQL · Flyway · JUnit · Docker**

[🌐 Probar la demo](https://unigest-d9zx.onrender.com) · [💻 Ver el código](https://github.com/stiven-triana-dev/UniGest)

#### 🛍️ [VisagShop — Tienda virtual de ropa urbana](https://visagshop.onrender.com)

Tienda en línea con 108 productos, buscador, carrito, guía de tallas, cuentas de cliente y un panel para administrar productos y pedidos. Cada pedido queda guardado con un número antes de confirmarse por WhatsApp. Pasé los datos de producción de un esquema JSON a 12 tablas relacionadas sin perder nada, valido igual en el navegador y en el servidor, y tiene 40 pruebas (algunas contra PostgreSQL real), Prettier y ESLint en GitHub Actions.

**Node.js · Express · EJS · PostgreSQL · Sequelize · Render**

[🌐 Ver la tienda](https://visagshop.onrender.com) · [💻 Ver el código](https://github.com/stiven-triana-dev/VisagShop)

#### 📦 [VisagStock — Inventario por talla](https://visagstock.onrender.com)

Inventario de VisagShop: lleva las unidades de cada talla, guarda cada ingreso, despacho, devolución, baja y ajuste con su motivo, y avisa cuando algo se va a agotar. Nunca vende de más, ni siquiera con ventas al mismo tiempo (`SELECT … FOR UPDATE`). Tiene una cuenta de invitado que usa el mismo código real pero deshace todo al final, y 45 pruebas contra PostgreSQL real y en las pantallas.

**React 19 · TypeScript · Express 5 · PostgreSQL · Zod · Vitest · Render**

[🌐 Probar como invitado](https://visagstock.onrender.com) · [💻 Ver el código](https://github.com/stiven-triana-dev/VisagStock)

#### 🤖 [VisagAssist — Asistente con IA para VisagShop](https://visagassist.onrender.com/docs)

Servicio en Python que responde en español preguntas sobre la tienda con datos reales: productos, tallas, precios y, para cada cliente, sus propios pedidos. La IA nunca escribe SQL: solo elige entre ocho herramientas de solo lectura que yo programé. Con RAG y pgvector responde también con los documentos de la tienda (tallas, pagos, envíos). Tiene identidad firmada con JWT, límites de uso, defensas contra *prompt injection*, 455 pruebas con pytest y 52 casos de evaluación del agente. Funciona con Claude o Gemini y está integrado como chat en VisagShop.

**Python · FastAPI · SQLAlchemy · PostgreSQL · pgvector · APIs de Claude y Gemini · pytest · Docker**

[🌐 Ver la API](https://visagassist.onrender.com/docs) · [💻 Ver el código](https://github.com/stiven-triana-dev/VisagAssist)

#### 🧪 [VisagQA — Pruebas de punta a punta](https://github.com/stiven-triana-dev/VisagQA)

Pruebas automáticas que usan mis aplicaciones como una persona y prueban sus APIs: 45 pruebas de navegador con Playwright y 117 comprobaciones de API con Postman y Newman. Encontraron 6 errores reales, que corregí en cada proyecto. Corren en GitHub Actions en cada cambio y revisan lo publicado de lunes a viernes.

**Playwright · TypeScript · Postman · Newman · GitHub Actions**

[💻 Ver el proyecto](https://github.com/stiven-triana-dev/VisagQA)

#### 📊 [VisagData — Análisis de ventas](https://github.com/stiven-triana-dev/VisagData)

Proceso de datos que parte de ventas de ejemplo con errores a propósito (ciudades mal escritas, métodos de pago repetidos) y termina en un tablero de Power BI. Limpio y modelo los datos con dbt en un modelo estrella, con 40 pruebas de calidad de datos (entre ellas, una que comprueba que las ventas cuadren), y GitHub Actions revisa que los archivos del tablero coincidan con el proceso.

**Python · SQL · dbt · DuckDB · Power BI (DAX)**

[💻 Ver el proyecto y el tablero](https://github.com/stiven-triana-dev/VisagData)

#### 🧾 [VisagCompras — Proveedores y compras (en construcción)](https://github.com/stiven-triana-dev/VisagCompras)

API en C# con ASP.NET Core (.NET 10) para registrar a quién le compra mercancía VisagShop. La primera etapa está lista: proveedores con validación del NIT de la DIAN, NIT único incluso con solicitudes simultáneas, errores en español, documentación con Scalar y 38 pruebas con xUnit contra PostgreSQL real. Sigo con las órdenes de compra.

**C# · .NET 10 · ASP.NET Core · Entity Framework Core · PostgreSQL · xUnit**

[💻 Ver el código](https://github.com/stiven-triana-dev/VisagCompras)

> Las demos usan el plan gratuito de Render: la primera visita puede tardar cerca de un minuto mientras el servicio despierta.

---

### 🛠️ Tecnologías

**Backend:** Java · Spring Boot · C# · .NET · Node.js · Express · Python · FastAPI  
**Frontend:** React · TypeScript · HTML · CSS · JavaScript · EJS  
**Datos:** PostgreSQL · SQL · Flyway · Entity Framework Core · Sequelize · SQLAlchemy · dbt · DuckDB · Power BI  
**IA:** APIs de Claude y Gemini, tool use, RAG con pgvector, evaluaciones de agentes  
**Calidad:** Playwright · Postman · JUnit · Mockito · xUnit · pytest · Vitest · node:test · ESLint · ruff · mypy · GitHub Actions  
**Herramientas:** Git · Docker · Linux (WSL) · Render · Neon

**Idiomas:** español nativo · inglés B1 (en formación)

---

### 🎯 Ahora estoy

- Buscando mi primera oportunidad como desarrollador junior o en QA (remoto o híbrido).
- Mejorando mis proyectos con lo que aprendo: pruebas, documentación y despliegue.
- Practicando inglés.

### 📫 Contacto

- **Portafolio:** [stiven-triana-dev.github.io](https://stiven-triana-dev.github.io)
- **LinkedIn:** [linkedin.com/in/stiven-triana-dev](https://www.linkedin.com/in/stiven-triana-dev)
- **Correo:** stivenxtriana.dev@gmail.com
- **GitHub:** [@stiven-triana-dev](https://github.com/stiven-triana-dev)
