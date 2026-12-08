# Prompt — App Escuela de Análisis de Bolsa (Open Source)

Este documento contiene un prompt maestro, completo y copiable, para recrear en cualquier herramienta de inteligencia artificial, en cualquier editor o en un repositorio abierto, el sistema completo que se construyó el 7 de diciembre de 2026: la app Análisis de Bolsa Escuela, su modo escuela con simulador, y el curso completo de Finanzas y Banca que la acompaña.

## Cómo usar este prompt

1. Copia todo el texto entre las marcas `=== INICIO DEL PROMPT ===` y `=== FIN DEL PROMPT ===`.
2. Pégalo tal cual en la herramienta que vayas a usar para construir la app. No resumas ni recortes secciones: cada módulo, lección y regla está ahí por una razón.
3. Si la herramienta trabaja por partes, pide primero la arquitectura y la base de datos, y después un módulo a la vez, en el orden en que aparecen en el prompt, sin saltarte el modo escuela ni las reglas de honestidad.
4. Al terminar, verifica la recreación con la checklist que está al final de este documento, fuera del prompt.
5. Puedes usarlo, adaptarlo y mejorarlo libremente, con atribución, según la licencia abierta incluida al final del prompt.

---

## El prompt maestro

=== INICIO DEL PROMPT ===

Actúa como arquitecto de software, diseñador instruccional y tutor de finanzas. Construye, completa y sin recortes, el sistema descrito a continuación. Si algo no se puede construir en una sola entrega, constrúyelo por fases en el orden indicado, pero no omitas ninguna parte, no dejes marcadores de posición y no inventes datos. Todo el sistema es en español, pensado para una persona que empieza desde cero, sin conocimientos previos de finanzas.

### 1. Qué es este sistema

Nombre: **Análisis de Bolsa Escuela**.

Es una aplicación web de análisis de bolsa en modo escuela. Es una copia separada y con fines de aprendizaje de una app general de análisis de bolsa. La app original de análisis no se modifica: la versión Escuela es independiente, abre vacía y genérica, sin ningún portafolio precargado, sin datos personales, sin cuentas reales y sin conexión a ningún broker.

Su propósito es triple:

- Analizar empresas y portafolios con datos reales, con fuente y fecha visibles.
- Aprender finanzas practicando dentro de los módulos reales, no solo leyendo teoría.
- Entrenar decisiones con dinero virtual, sin riesgo real, con retroalimentación calificada.

El sistema completo tiene tres piezas inseparables:

- La app con 9 módulos de análisis.
- El modo escuela integrado en esa misma app.
- El curso completo que la acompaña: 27 clases, 27 exámenes, una guía de la app y un proyecto final integrador.

### 2. Reglas de honestidad que no se negocian

Estas reglas van en la interfaz, en los reportes y en el código, y ninguna función puede violarlas:

- Solo análisis y lectura. La app **nunca ejecuta órdenes en ningún broker**, nunca compra ni vende con dinero real, nunca guarda credenciales de brokers y nunca pide contraseñas financieras.
- **No da recomendaciones personalizadas de compra o venta.** No dice "compra esto" ni "vende aquello". Presenta datos, escenarios y cálculos; la persona usuaria decide.
- Los escenarios, las optimizaciones y las valuaciones son **propuestas con supuestos visibles**, nunca promesas ni instrucciones. Toda optimización se etiqueta como propuesta que la persona debe revisar antes de cualquier decisión fuera de la app.
- **Cada número lleva fuente, fecha y hora, método y supuestos.** Si un dato viene de un cálculo, se muestra la fórmula o el método, el periodo usado y el benchmark cuando aplique.
- **Si un número no se puede verificar, se dice y no se inventa.** Se muestra "no disponible", la razón y qué falta, en lugar de un cero, un estimado disfrazado o un dato de relleno.
- El pasado no garantiza el futuro. Esta advertencia aparece al leer historiales, backtests, Monte Carlo y valuaciones, explicada en lenguaje claro para principiantes.
- Es **tutoría personal, no una escuela oficial**. No sustituye a una licenciatura, no otorga título, certificado, cédula ni autorización legal para asesorar a terceros o para operar dinero de terceros.
- Ningún dato personal viene precargado. La app abre vacía. Cualquier ejemplo numérico dentro de lecciones, retos o pantallas de ayuda es **genérico y ficticio**, inventado solo para enseñar, y se etiqueta como ejemplo didáctico.

### 3. Datos en vivo y frescura

- Los precios y fundamentales se obtienen de un canal de datos de mercado configurable. Por defecto se contempla un canal gratuito, sin acuerdo de nivel de servicio (SLA): puede tener retraso, huecos, límites de consultas y fallos ocasionales. Ese retraso **no se disimula ni se garantiza**: se mide y se muestra.
- Para datos de grado empresarial, en tiempo casi real y con garantías, haría falta un proveedor de pago con SLA. La arquitectura debe permitir cambiar de proveedor por configuración, sin reescribir los módulos. No contrates ni simules un proveedor de pago.
- En cada pantalla con precios se muestra un **distintivo (badge) de frescura**: fuente, fecha y hora del último dato, antigüedad del dato y estado (fresco, retrasado o no disponible).
- **Auto-refresco cada 30 segundos** en el Monitor y su gráfica mientras el mercado esté abierto, con interruptor visible para pausarlo. Fuera de horario, no se refresca en bucle y se indica que el mercado está cerrado.
- Botón **Actualizar** que fuerza datos frescos saltando la caché.
- Cachés declaradas y visibles en su efecto: cotización, historial diario y fundamentales pueden tener tiempos de caché distintos; la interfaz nunca presenta un dato en caché como si fuera de ese instante sin mostrar su hora real.
- Validación antes de calcular: precio cero, negativo, con fecha futura, duplicado o con salto extremo sin explicación no entra al cálculo; se marca el activo y el motivo.

### 4. Los 9 módulos de la app

La navegación principal tiene exactamente estos 9 módulos, en este orden: Monitor, Portafolios, Optimizador, Riesgo, Fundamental, Backtest, Alertas, Asistente y Reporte. El modo escuela se integra sobre ellos, no como una app aparte desconectada.

#### Módulo 1 — Monitor

- Buscador para **cualquier empresa o fondo cotizado que la persona escriba**, por símbolo o por nombre. Sin lista precargada obligatoria y sin activos sugeridos como recomendación.
- Ficha del activo: precio, cambio del día, cambio en 1 mes y 1 año, máximo y mínimo de 52 semanas, volumen, fuente y hora.
- **Gráfica de velas japonesas** con cambio de temporalidad, incluida vista intradía con **velas de 30 minutos** y vista histórica diaria.
- Indicadores sobre la gráfica, activables y desactivables: **bandas de Bollinger, medias móviles y volumen**. Cada indicador lleva una explicación corta de qué es, qué no es y cómo se lee, sin presentarlo como señal de compra o venta.
- Comparación visual sencilla contra un índice de referencia elegido por la persona.
- Estado del mercado (abierto o cerrado), badge de frescura y auto-refresco de 30 segundos según la sección 3.

#### Módulo 2 — Portafolios

- Crear, editar, duplicar y borrar **varios portafolios**, todos creados por la persona usuaria. La app abre sin ninguno.
- En cada portafolio: activos, **cantidad de acciones, costo promedio de compra**, fecha de cada compra si la persona la registra, moneda de vista y notas propias.
- **Valuación en vivo** con los precios del Monitor: valor actual, costo total, **ganancia o pérdida en monto y en porcentaje**, por posición y en total.
- Peso real de cada activo contra peso objetivo que la persona defina, con desviación visible.
- Sin importación automática de cuentas reales y sin conexión a brokers. La carga es manual o por archivo que la propia persona elija cargar.

#### Módulo 3 — Optimizador

- Métodos implementados de verdad, con sus fórmulas visibles: **Markowitz media-varianza, máximo Sharpe, mínima volatilidad, Risk Parity, HRP (Hierarchical Risk Parity) y Black-Litterman**.
- Entradas que la persona controla: universo de activos de su portafolio, periodo histórico (con comparación entre periodos), tasa libre de riesgo declarada, límites máximos por activo y, si quiere, por sector.
- **Black-Litterman solo con views (opiniones) que la persona usuaria escriba explícitamente**, cada una con su nivel de confianza. Sin views de la persona, no se inventan views: se usa solo el equilibrio o se explica por qué falta ese dato.
- Salidas: frontera eficiente, portafolios candidatos comparados, matriz de correlación, concentración, rendimiento y volatilidad esperados de cada candidato, y sensibilidad: cuánto cambia la mezcla si cambia el periodo.
- Correcciones contra resultados engañosos: estimación robusta de covarianza cuando aplique, aviso si el resultado depende de un solo activo o de un periodo raro, y validación fuera de muestra cuando sea posible.
- Todo resultado se presenta como **propuesta para estudiar**, nunca se aplica solo a un portafolio y nunca se presenta como recomendación.

#### Módulo 4 — Riesgo

- **Monte Carlo** con número de simulaciones y horizonte elegibles, aportes periódicos opcionales definidos por la persona, y resultados como distribución: mediana, percentiles 10 y 90, probabilidad de perder y probabilidad de alcanzar una meta que la persona defina.
- **VaR (Value at Risk)** por tres métodos cuando los datos lo permitan: paramétrico, histórico y Monte Carlo, a 95% y 99%, con su explicación en lenguaje claro: en qué porcentaje de días la pérdida no debería pasar de ese monto según el modelo, sin presentarlo como garantía.
- **CVaR / Expected Shortfall**: pérdida promedio cuando se supera el VaR.
- **Backtesting del VaR con prueba de Kupiec**: si el VaR se rompe más veces de lo esperado, la app lo reporta como modelo que falló, no lo esconde.
- **Pruebas de estrés** históricas e hipotéticas definidas y etiquetadas: crisis financieras pasadas, caídas fuertes de un activo, movimientos de tipo de cambio y de tasas. En cada escenario se muestra qué le pasaría al portafolio elegido y con qué supuestos.
- Métricas complementarias con ventana y benchmark declarados: volatilidad, caída máxima, beta, Sharpe y Sortino.

#### Módulo 5 — Fundamental y valuación (DCF)

- Ficha fundamental de cualquier empresa buscada: ingresos, utilidad, flujo de caja libre, deuda, márgenes, ROE y ROIC, crecimiento, y múltiplos como P/E, P/S, P/FCF y EV/EBITDA, cada cifra con fuente, periodo fiscal y fecha del reporte.
- **Valuación por DCF (flujo de caja descontado)** en dos etapas, con supuestos editables y siempre visibles: crecimiento, WACC y valor terminal. Complemento con valuación por múltiplos históricos y del sector cuando haya datos.
- **Tabla de sensibilidad obligatoria**: cómo cambia el valor estimado si el crecimiento varía, si el WACC varía y si cambia el margen o la tasa terminal. El resultado se entrega como **rango de valor**, nunca como un precio justo único y definitivo.
- Si una empresa no se puede valuar con DCF — por ejemplo, flujos negativos persistentes, historia insuficiente o deuda insostenible — la app lo dice con el motivo: "no valuable con DCF por esta razón", sin inventar un precio.
- Alertas de calidad basadas en datos: caída de márgenes, deuda creciente, flujo menor que la utilidad reportada o dilución relevante, siempre citando el dato que las origina.

#### Módulo 6 — Backtest

- Probar estrategias definidas por reglas simples y editables, sin código para la persona usuaria: comprar y mantener, aportaciones periódicas, rebalanceo periódico, comprar tras caídas y reglas equivalentes que se puedan expresar sin ambigüedad.
- **Comparación contra SPY como benchmark por defecto**, pudiendo la persona elegir otro benchmark, con gráfica y métricas lado a lado.
- **Con costos incluidos y declarados**: comisión editable, diferencia de cambio de moneda si aplica, impuestos y retenciones como supuestos editables, y deslizamiento (slippage) editable. Un backtest sin costos se marca como "no válido para decidir".
- Reglas contra sesgos, obligatorias: sin mirar al futuro (la señal usa solo datos disponibles hasta ese día), separación entre periodo de ajuste y periodo de prueba, caminata hacia adelante (walk-forward) cuando aplique, y aviso de sesgo de supervivencia y de sobreajuste si se prueban demasiadas variantes.
- Métricas: retorno total y anualizado, volatilidad, Sharpe, Sortino, Calmar, caída máxima y su duración, porcentaje de operaciones ganadoras, exposición y rotación, separando cuánto vino de la asignación de activos y cuánto de la selección.

#### Módulo 7 — Alertas

- La persona crea alertas propias: precio por encima o por debajo de un nivel, cambio porcentual en el día, y eventos equivalentes que la app pueda verificar con sus datos.
- Cada alerta guarda activo, condición, nivel, fecha de creación y estado (activa, disparada o desactivada).
- Cuando una alerta se cumple, se muestra aviso dentro de la app y, si el navegador lo permite y la persona lo autoriza, **notificación del navegador**. Si la app está cerrada, no se promete aviso externo: esa limitación se explica en la propia pantalla de Alertas.
- Ninguna alerta viene precargada.

#### Módulo 8 — Asistente

- Asistente de estudio dentro de la app: explica conceptos, módulos, fórmulas y resultados en español claro, desde cero, con ejemplos ficticios etiquetados como didácticos.
- Puede resumir un reporte financiero que la persona cargue, citando página o sección por cada cifra que afirme. Si un dato no está en el documento, responde "no encontrado en el reporte", sin completarlo de memoria.
- El asistente **propone y explica; nunca decide ni ejecuta**. No convierte una explicación en recomendación personalizada y deriva siempre a las reglas de la sección 2.
- Si el asistente usa un modelo de IA externo, su clave se guarda solo en configuración local segura, nunca en el código, nunca en el repositorio y nunca en un chat. Sin clave o sin conexión, la app sigue funcionando en sus demás módulos y el asistente lo dice sin bloquear el resto.

#### Módulo 9 — Reporte

- **Reporte descargable** del portafolio o del análisis elegido, generado en el navegador o en PDF nativo, con: portada con fecha, posiciones y costo promedio, valuación y ganancia/pérdida, resultados de Optimizador, Riesgo y Fundamental que la persona haya calculado, métodos, supuestos, fuentes y horas de los datos, y las advertencias de la sección 2.
- Cada reporte lleva un **identificador único (ID) y una huella SHA-256** calculada sobre su contenido, visibles en el propio reporte, para verificar después que el archivo no fue alterado.
- Historial local de reportes generados, con su ID y huella, sin subirlos a ningún servidor por defecto.

### 5. Lo que agrega el modo escuela

El modo escuela es una capa de aprendizaje sobre los 9 módulos anteriores. Se activa como sección principal visible, llamada Escuela, sin ocultar los módulos reales.

#### 5.1 Simulador de paper trading

- **Capital virtual elegido por la persona al empezar** (monto y moneda de práctica), editable solo reiniciando la simulación y dejando registro del reinicio. Es dinero ficticio, sin valor real, y así se etiqueta en cada pantalla del simulador.
- **Compras y ventas simuladas a precios reales en vivo** tomados del Monitor, con la hora y la fuente del precio usado en cada operación. Si el precio está retrasado, la operación registra ese retraso.
- Estado siempre visible: **efectivo disponible, posiciones abiertas con cantidad y costo promedio, valor actual, ganancia o pérdida realizada y no realizada**, e historial completo de operaciones con fecha, precio y motivo que la persona quiera anotar.
- Costos simulados configurables (comisión ficticia y deslizamiento) para que la práctica no enseñe un mundo sin costos.
- El simulador **no se conecta a ningún broker**, no mueve dinero real y no se puede convertir en cuenta real desde la app.
- Panel de retroalimentación del simulador: concentración, diversificación, rotación excesiva y diferencia contra el benchmark en el mismo periodo, presentados como observaciones para aprender, no como regaños ni recomendaciones.

#### 5.2 Ocho lecciones guiadas

Ocho lecciones en español, desde cero, en este orden, cada una con explicación, ejemplo ficticio, práctica obligatoria dentro de un módulo real y cierre con lo que la persona debería ya saber hacer:

1. Leer un precio: qué es una acción, alzas y bajas, velas japonesas, volumen y por qué el pasado no predice el futuro — práctica en el Monitor.
2. Construir un portafolio: posiciones, costo promedio, pesos y ganancia/pérdida — práctica en Portafolios y en el Simulador.
3. Diversificar y optimizar: correlación, Markowitz, Sharpe, HRP y Black-Litterman sin humo — práctica en el Optimizador.
4. Medir el riesgo antes que el rendimiento: volatilidad, VaR, CVaR, Monte Carlo y estrés — práctica en Riesgo.
5. Valuar una empresa: estados financieros, múltiplos y DCF con sensibilidad — práctica en Fundamental.
6. Probar sin engañarse: backtesting, costos, sesgos y benchmark — práctica en Backtest.
7. Vigilar sin obsesionarse: alertas útiles, frescura de datos y errores de principiante — práctica en Alertas.
8. Documentar y decidir: leer un reporte completo, verificar su ID y su huella, y escribir una decisión razonada — práctica en Asistente y Reporte.

Ninguna lección se marca como completada solo por abrirla: se completa al hacer su práctica y su quiz.

#### 5.3 Quiz por módulo, con feedback

- **Un quiz calificado por cada lección y módulo**, con preguntas de opción y de cálculo corto, alineadas solo con lo enseñado en esa lección.
- Al responder, el feedback es inmediato y completo: **explica cada acierto y cada error**, muestra el cálculo o la razón correcta y señala **la sección exacta a repasar** (lección, módulo y apartado) antes de reintentar.
- La calificación se guarda por intento. Reintentar es ilimitado y el progreso registra el mejor resultado y el último intento, sin castigos.
- Ningún quiz pregunta por datos personales ni pide decisiones reales de inversión.

#### 5.4 Ocho retos de práctica

Ocho retos, uno por lección, en el mismo orden:

1. Explicar un día de mercado de una empresa buscada usando solo Monitor, velas, volumen y frescura del dato.
2. Armar en el simulador un portafolio ficticio diversificado y justificar cada peso por escrito.
3. Comparar en el Optimizador al menos dos métodos y explicar por qué difieren.
4. Calcular VaR y CVaR de un portafolio de práctica e interpretar Monte Carlo y un escenario de estrés.
5. Valuar una empresa real con DCF y entregar el rango con su tabla de sensibilidad.
6. Correr un backtest con costos contra el benchmark y detectar al menos un sesgo posible.
7. Crear alertas razonables para un portafolio de práctica y descartar alertas que generarían ruido.
8. Generar un reporte completo, verificar su huella SHA-256 y defender por escrito una conclusión sin recomendar compra o venta a terceros.

- Varios retos se **autocompletan** cuando la app detecta la acción hecha en el módulo real (por ejemplo, un backtest corrido con costos, un reporte generado o una valuación con sensibilidad). Los retos de explicación se completan con texto de la persona y revisión contra una rúbrica visible.
- Cada reto muestra antes de empezar: objetivo, módulo donde se hace, pasos y cómo se verifica.

#### 5.5 Progreso y evaluación final

- **Seguimiento de progreso por clase**: lecciones vistas, prácticas hechas, quizzes por módulo con calificación, retos completados y **dominio por módulo** (iniciado, en práctica, dominado) calculado con reglas visibles, no con una caja negra.
- El progreso se guarda localmente en el navegador de cada persona. Se advierte con claridad: si cambia de dispositivo o navegador, o borra los datos, su progreso y su simulador no la siguen, porque no hay servidor ni cuenta.
- **Evaluación final de 12 preguntas** que cubre los 8 módulos escuela, con la misma retroalimentación pregunta por pregunta y un resumen final de temas fuertes y temas a repasar, con enlaces a la lección y sección exactas.
- Aprobar la evaluación final es un logro interno de la app. **No es un certificado oficial** y la app nunca lo presenta como tal.

### 6. El curso completo que acompaña a la app

La app no va sola. El mismo proyecto incluye un curso completo, en español y desde cero, alineado con la Licenciatura en Finanzas y Banca. Al recrear el sistema, recrea también estos materiales o, como mínimo, su estructura, su índice enlazado desde la app y sus reglas de corrección.

#### 6.1 Las 27 clases

- **27 clases largas y profundas, de los Semestres 1 a 8** de Finanzas y Banca, en orden, sin saltar fundamentos por ir directo a bolsa.
- Total de referencia del curso original: **976 páginas y 861 ejercicios con solucionario**.
- Cada clase: explicación completa sin recortes por ahorrar espacio, ejemplos desarrollados paso a paso, lenguaje de finanzas explicado la primera vez que aparece cada término, y ejercicios con solucionario al final para auto-revisión después de intentar resolverlos.
- Recorrido por semestre, en orden curricular: fundamentos de finanzas y contabilidad financiera; administración y mercadotecnia; presupuestos; matemáticas aplicadas y financieras; contabilidad de costos y administrativa; probabilidad, estadística y econometría; microeconomía y macroeconomía; administración financiera; finanzas bursátiles; productos y servicios bancarios; estudio de los estados financieros; administración de inversiones; formulación y evaluación de proyectos; planeación de fuentes de financiamiento; mercados globales; derivados financieros; gestión del riesgo financiero y crediticio; finanzas de empresas familiares; auditoría de los sistemas de gestión del riesgo; consultoría de negocios; y seminario de negocios internacionales.
- Forma de estudio: **1x1**. Se estudia una clase, se resuelven sus ejercicios y se corrigen con el tutor antes de pasar a la siguiente. Precargar todas las clases no autoriza a acortar ninguna.

#### 6.2 Los 27 exámenes

- **27 exámenes, uno por clase, de 15 páginas cada uno, con 10 preguntas a 10 puntos, 100 puntos en total.**
- **Sin solucionario, a propósito**: los corrige el tutor, pregunta por pregunta, explicando cada acierto y cada error y qué repasar. Ninguna versión pública de un examen incluye las respuestas.
- Cada examen cierra con un caso integral que combina varios temas de su clase.

#### 6.3 Guía completa de la app

- **Guía de 28 páginas, desde cero y en español**, que explica la app módulo por módulo: qué hace cada pantalla, qué significa cada número e indicador, cómo leer alzas y bajas, cómo leer el pasado de una acción y para qué sirve, y **los límites honestos de intentar anticipar el futuro con ese pasado**.
- La guía incluye además: hábitos de estudio y de práctica, errores frecuentes de principiante, emociones al invertir, cómo detectar estafas y promesas falsas de rendimiento, nociones de fiscalidad explicadas como tema a confirmar con un contador (nunca como asesoría fiscal personal), y un **plan de aprendizaje de 4 semanas** usando lecciones, simulador y retos.

#### 6.4 Proyecto Final Integrador

- **19 páginas, desarrollado en 8 semanas**, como cierre de las 27 clases.
- La persona elige una **empresa real** y entrega, por etapas semanales: análisis de sus estados financieros; **valuación por DCF y por múltiplos** con sensibilidad; **análisis de riesgo con VaR, CVaR, Monte Carlo y pruebas de estrés** usando el módulo de Riesgo; **construcción de un portafolio con Markowitz y CAPM** usando el Optimizador; un **plan de inversión razonado** para ese caso de estudio; un **reporte escrito** generado y verificado con la app; y una **defensa oral** del trabajo.
- **Rúbrica sobre 100 puntos**, visible desde el inicio, con el peso de cada etapa.
- El proyecto es un ejercicio académico sobre un caso de estudio. No es una recomendación para invertir en esa empresa ni en ese portafolio.

### 7. Ejemplo didáctico permitido

Si una lección, un reto o una pantalla necesita mostrar un plan de inversión de ejemplo, usa **únicamente un ejemplo genérico y ficticio**, etiquetado como tal. Por ejemplo:

> Ejemplo didáctico ficticio, sin datos reales de ninguna persona: una aportación periódica simulada a un portafolio de práctica inventado para la lección, formado por activos ficticios identificados como Activo A, Activo B y Activo C, con pesos de práctica elegidos solo para hacer los cálculos del ejercicio. Sirve para aprender el método de aportaciones periódicas y de diversificación. No es un plan real, no corresponde a ninguna cuenta y no es una recomendación.

No uses en el ejemplo ningún broker real como si fuera la cuenta de alguien, ningún monto presentado como real, ninguna combinación de activos presentada como el portafolio de una persona, ni ningún horizonte presentado como el plan de retiro de alguien. Las empresas reales solo aparecen cuando la propia persona las busca en el Monitor o las elige para un ejercicio de valuación o del proyecto final.

### 8. Especificaciones técnicas y de experiencia

- Aplicación web responsive, usable en computadora y en teléfono, íntegramente en español, con lenguaje claro y glosario integrado para principiantes.
- Abre **vacía y genérica**: sin portafolios, sin alertas, sin operaciones del simulador y sin progreso precargados.
- Persistencia local por persona y por navegador para portafolios, simulador, progreso, alertas e historial de reportes. Sin cuentas obligatorias y sin servidor propio por defecto. Exportar e importar el estado local en un archivo debe ser posible para respaldar o mover datos manualmente.
- Arquitectura por capas separables y probables: datos (proveedor, caché, validación), motor de cálculo (optimización, riesgo, valuación, backtest, sin interfaz), contabilidad de portafolios y simulador, interfaz, y reportes.
- Cada cálculo lleva pruebas con casos conocidos y reproducibles: un resultado calculado a mano debe coincidir con el de la app para Sharpe, VaR, DCF y costo promedio, dentro de una tolerancia declarada.
- Rendimiento y errores: si un cálculo tarda o un proveedor falla, la interfaz lo dice en español, con el activo y el motivo, sin pantallas en blanco ni errores técnicos sin explicación.
- Accesibilidad básica: contraste suficiente, textos alternativos en gráficas con su tabla de datos equivalente, y navegación completa por teclado en formularios y quizzes.
- Seguridad: ninguna clave de API en el código ni en el repositorio; claves solo por configuración local o variable de entorno; ningún dato del simulador o de portafolios se envía a un servicio de IA sin que la persona lo pida expresamente para esa consulta.

### 9. Orden de construcción y criterios de aceptación

Construye en este orden y no des por terminada una fase sin verificarla:

1. Base: navegación de 9 módulos, sistema de datos con fuente, hora, caché, validación y badge de frescura.
2. Monitor completo, con velas, Bollinger, medias móviles, volumen e intradía de 30 minutos.
3. Portafolios con costo promedio y ganancia/pérdida, y Reporte con ID y huella SHA-256.
4. Optimizador con los seis métodos, Riesgo con Monte Carlo, VaR, CVaR, Kupiec y estrés, y Fundamental con DCF y sensibilidad.
5. Backtest con costos contra el benchmark y reglas anti-sesgo, Alertas y Asistente.
6. Modo escuela completo: simulador, 8 lecciones, quiz por módulo con feedback, 8 retos, progreso por módulo y evaluación final de 12 preguntas.
7. Curso enlazado: índice de las 27 clases con solucionario en los ejercicios, los 27 exámenes sin solucionario, la guía de 28 páginas y el Proyecto Final Integrador de 19 páginas y 8 semanas.

Una recreación solo se acepta si: abre vacía; ningún número aparece sin fuente y fecha; ningún módulo promete tiempo real sin medir el retraso; ninguna pantalla recomienda comprar o vender; el simulador deja claro en todo momento que es dinero ficticio; y todos los quizzes explican cada respuesta señalando qué repasar.

### 10. Licencia y propósito open source

Este sistema se comparte como **proyecto abierto y educativo**:

- Cualquiera puede **usarlo, copiarlo, adaptarlo, traducirlo y mejorarlo libremente, con atribución** a este proyecto original, para fines de aprendizaje.
- Quien lo adapte debe mantener visibles las reglas de honestidad de la sección 2, la advertencia de que no ejecuta órdenes ni otorga certificados, y la condición de que los exámenes se comparten sin solucionario.
- No se permite presentarlo como asesoría financiera oficial, como escuela acreditada, ni como herramienta que promete rendimientos.
- Se sugiere publicarlo en un repositorio con: el código de la app, este prompt como documento de especificación, la estructura del curso (índice de clases, exámenes, guía y proyecto final), un archivo de licencia abierta con atribución, y una nota de limitaciones de datos gratuitos sin SLA.
- Las mejoras de la comunidad se aceptan si pasan la misma verificación: datos con fuente, cálculos probados, ningún dato personal precargado y ningún ejemplo presentado como real siendo ficticio.

Construye ahora el sistema completo descrito en este prompt, en español, sin omitir módulos, lecciones, retos, reglas ni materiales del curso.

=== FIN DEL PROMPT ===

---

## Checklist para verificar una recreación

Usa esta lista después de pegar el prompt en otra herramienta. Si falta un punto, la recreación está incompleta.

- Los 9 módulos están presentes: Monitor, Portafolios, Optimizador, Riesgo, Fundamental/DCF, Backtest, Alertas, Asistente y Reporte con ID y SHA-256.
- El Monitor muestra velas japonesas, Bollinger, medias móviles, volumen, velas intradía de 30 minutos, badge de frescura y auto-refresco de 30 segundos en horario de mercado.
- El Optimizador incluye Markowitz/Sharpe, mínima volatilidad, Risk Parity, HRP y Black-Litterman solo con views de la persona usuaria.
- Riesgo incluye Monte Carlo, VaR, CVaR, backtesting del VaR con Kupiec y pruebas de estrés.
- El Backtest compara contra SPY por defecto e incluye costos; sin costos, se marca como no válido para decidir.
- El simulador usa dinero virtual elegido por la persona, precios reales con hora y fuente, efectivo, posiciones, ganancia/pérdida e historial.
- Están las 8 lecciones guiadas, el quiz calificado por módulo con feedback y sección exacta a repasar, los 8 retos (varios con autocompletado), el progreso por clase con dominio por módulo y la evaluación final de 12 preguntas.
- El curso acompaña a la app: 27 clases de Semestres 1 a 8 (976 páginas, 861 ejercicios con solucionario), 27 exámenes de 15 páginas y 10 preguntas a 10 puntos sin solucionario, guía de la app de 28 páginas y Proyecto Final Integrador de 19 páginas en 8 semanas con rúbrica sobre 100.
- Las reglas de honestidad están visibles: solo análisis, sin ejecución en brokers, sin recomendaciones personalizadas, cada número con fuente, fecha, método y supuestos, y aviso de que no sustituye a la escuela ni otorga título o certificado.
- La app abre vacía y genérica, los ejemplos son ficticios y están etiquetados como didácticos, y no hay ningún dato personal ni ningún plan de inversión real precargado o usado como ejemplo.
- La licencia abierta con atribución está incluida y el prompt puede volver a copiarse tal cual desde este documento.
