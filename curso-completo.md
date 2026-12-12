# Gestión de riesgos

> Medir y controlar los riesgos de una institución financiera y la plataforma que lo hace posible: datos de riesgo y BCBS 239, motores de VaR y *expected shortfall*, crédito con PD, LGD, EAD, *scoring* y NIIF 9, límites y alertas en tiempo real, aprendizaje automático y su validación, liquidez, tasas y cambio, riesgo operacional, tecnológico y ciber, capital de Basilea, pruebas de estrés y reportes regulatorios automatizados.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/gestion-de-riesgos/

---

# Tabla de contenido

*Los 19 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/gestion-de-riesgos/temario.html.

## Parte 1 · El oficio y la plataforma de riesgos

Qué es un riesgo para una institución financiera, quién lo gestiona y con qué sistemas y datos se mide todos los días.

### 01. Qué es gestionar riesgos en una institución financiera

Los tipos de riesgo, el apetito de riesgo, las tres líneas de defensa y el lenguaje de las pérdidas.

- Riesgo, incertidumbre y pérdida: por qué el banco no busca riesgo cero
- El mapa de riesgos: mercado, crédito, liquidez, tasa de interés, cambio, operacional, tecnológico, modelo y reputación
- Identificar, medir, controlar, reportar: el ciclo de la gestión de riesgos
- Apetito, tolerancia y límites: del directorio a la mesa de operaciones
- Las tres líneas de defensa: el negocio, la unidad de riesgos y la auditoría interna
- Pérdida esperada, pérdida inesperada y pérdida extrema: qué cubre el precio, qué cubre el capital y qué nadie cubre
- Casos Barings (1995) y crisis de 2008: el control que existía en el papel
- El banco ficticio del curso: su balance y sus riesgos

**Laboratorios**

- El balance del banco del curso: toca cada partida y mira qué riesgos la afectan, quién los vigila y qué sistema los mide
- Apetito de riesgo: fija límites por tipo de riesgo y mira qué operaciones del día quedan dentro, cerca o fuera

**La idea clave:** Cada riesgo con dueño, medida y límite, y una función independiente que lo vigila.

### 02. La plataforma de riesgos: de los sistemas fuente al tablero

El mapa tecnológico de la gestión de riesgos: de dónde salen los datos, qué motores calculan, dónde se guardan los resultados y cómo llegan a quien decide.

- Los sistemas fuente: *core* bancario, tesorería, tarjetas, contabilidad y datos de mercado (el *core* está en Cómo funciona un banco)
- El almacén de datos de riesgo: una sola versión de posiciones, clientes, garantías y precios
- Los motores de cálculo: mercado, crédito, liquidez, ALM y capital
- El ciclo diario: lote nocturno, cálculo intradía y cierre de mes
- Límites, alertas, tableros y reportes: la capa que ve el usuario
- Comprar, construir o combinar: plataformas comerciales de riesgo como ejemplos del mercado, bibliotecas abiertas y desarrollos propios
- *Regtech* y *suptech*: la tecnología del regulado y la del supervisor

**Laboratorios**

- Sigue un dato: elige un crédito, una posición en bonos o un depósito del banco y mira por qué sistemas pasa hasta aparecer en el tablero del directorio
- La noche de la plataforma: corre el lote nocturno paso a paso y luego retrasa la carga de un sistema fuente; mira qué cálculos y qué reportes quedan sin datos

**La idea clave:** La gestión de riesgos es tan buena como su plataforma: un modelo excelente sobre datos incompletos da un número equivocado a tiempo.

### 03. Datos de riesgo: agregación, calidad y BCBS 239

Los principios que el supervisor exige para que un banco pueda sumar su riesgo rápido y bien, y la ingeniería de datos que los cumple.

- Lo que reveló 2008: bancos que no sabían en horas cuánto le debían a una contraparte
- Los principios de BCBS 239: gobierno, arquitectura, exactitud, integridad, oportunidad y adaptabilidad
- Identificadores únicos: cliente, contraparte, grupo económico y el LEI
- Linaje de datos: de qué sistema y qué transformación sale cada número
- Calidad de datos: reglas, indicadores y conciliación con la contabilidad
- Diccionario de datos y dueños de datos
- Las tuberías de datos y su orquestación (a fondo en Ingeniería de datos; el modelado, en Bases de datos)

**Laboratorios**

- Agrega la exposición: suma lo que el banco le presta a un grupo económico a través de tres sistemas con identificadores distintos y mira cuánto se escapa sin un identificador único
- Reglas de calidad: activa reglas sobre una carga de créditos con errores sembrados y mira qué atrapa cada una y cuánto cambia la provisión si no se corrigen

**Prácticas**

- Busca en la base pública de GLEIF el LEI de una empresa listada y sigue su relación con la empresa matriz. Qué observar: cómo un identificador global permite sumar exposiciones de varias filiales

**La idea clave:** No se puede gestionar un riesgo que no se puede sumar: identificadores únicos, linaje y calidad medida son parte del control de riesgos.

## Parte 2 · Riesgo de mercado y límites en tiempo real

Cuánto puede perder una cartera por movimientos de precios, tasas y monedas, cómo lo calcula un motor y cómo se vigila durante el día.

### 04. Rendimientos, volatilidad y colas: el lenguaje de las pérdidas

De los precios a la distribución de pérdidas, y por qué la normal promete menos desastres de los que ocurren.

- Rendimientos simples y logarítmicos, y la pérdida y ganancia (P&L) de una posición
- La distribución de pérdidas: media, desviación estándar, percentiles y horizonte
- Volatilidad histórica, ponderada exponencialmente (EWMA) y la regla de la raíz del tiempo
- Colas gruesas y asimetría: curtosis, gráficos Q-Q y los días de «25 desviaciones»
- Correlación y diversificación, y por qué la correlación sube en las crisis
- Las series de precios que alimentan al motor: fuentes, huecos y *snapshots* de cierre
- Caso LTCM (1998): modelos brillantes, correlaciones que se rompieron
- La matemática a fondo: Matemática del riesgo financiero, cap. 1 «Pérdidas, rendimientos y factores de riesgo»; Matemática del riesgo financiero, cap. 2 «Volatilidad condicional: EWMA y GARCH»; Matemática del riesgo financiero, cap. 7 «Correlación lineal, correlación de rangos y sus límites»

**Laboratorios**

- Colas gruesas: superpone la normal sobre los rendimientos diarios históricos de un índice y cuenta los días que la normal decía imposibles
- EWMA en vivo: mueve el factor λ y mira cómo reacciona la volatilidad estimada a un choque
- Diversificación: mueve la correlación entre dos activos y mira la volatilidad del portafolio en calma y en crisis

**Prácticas**

- Descarga precios históricos públicos de un índice bursátil en una hoja de cálculo o en Python, calcula los rendimientos diarios y su curtosis. Qué observar: cuántos días superan cuatro desviaciones estándar frente a lo que predice la normal

**La idea clave:** La pérdida es una distribución, no un número, y lo que importa está en la cola.

### 05. Valor en riesgo: paramétrico, histórico y Monte Carlo

La pérdida que no se supera con un nivel de confianza en un horizonte, calculada de tres maneras.

- La definición: el percentil de la distribución de pérdidas, VaR al 99 % a 10 días
- VaR paramétrico (varianza-covarianza): la fórmula VaR = z·σ·V y la matriz de covarianzas
- Factores de riesgo y mapeo de posiciones: de miles de instrumentos a decenas de factores
- VaR por simulación histórica: revivir los últimos 500 días sobre la cartera de hoy
- VaR por Monte Carlo: escenarios simulados y revaluación completa
- VaR marginal, incremental y por componentes: quién aporta el riesgo
- Lo que el VaR no dice: el tamaño de la pérdida más allá del umbral y la falta de subaditividad
- La matemática a fondo: Teoría del riesgo, cap. 18 «Métodos de medición de riesgo: valor en riesgo y pérdida máxima»; Matemática del riesgo financiero, cap. 3 «VaR paramétrico: delta-normal y delta-gamma»; Matemática del riesgo financiero, cap. 4 «VaR histórico, filtrado y Monte Carlo»

**Laboratorios**

- Tres VaR a la vez: la misma cartera del banco con el método paramétrico, histórico y Monte Carlo; mueve la confianza y el horizonte
- VaR por componentes: agrega o quita posiciones y mira cuál consume más riesgo de la cartera

**Prácticas**

- Con precios históricos públicos de tres activos, calcula en Python o R el VaR histórico y el paramétrico al 99 % de una cartera equiponderada. Qué observar: cuál de los dos es mayor y en qué periodos se separan

**La idea clave:** El VaR es un percentil: dice dónde empieza el desastre, no qué tan grande es.

### 06. *Expected shortfall* y *backtesting*: medir la cola y comprobar el modelo

La pérdida promedio en los peores días, y las pruebas automáticas que dicen cada día si un modelo de riesgo merece confianza.

- *Expected shortfall* (ES o CVaR): el promedio de las pérdidas más allá del VaR
- Medidas coherentes de riesgo: por qué ES es subaditiva y el VaR no
- Por qué Basilea pasó del VaR al 99 % al ES al 97,5 % en la revisión de la cartera de negociación (FRTB)
- *Backtesting*: contar las excepciones, los días en que la pérdida superó al VaR
- La prueba de Kupiec y la de Christoffersen
- El semáforo de Basilea y el multiplicador de capital
- El *backtesting* como proceso diario: P&L hipotético y real, explicación de las excepciones y archivo de evidencias
- La matemática a fondo: Matemática del riesgo financiero, cap. 5 «*Expected shortfall*: estimación, error y horizonte»; Matemática del riesgo financiero, cap. 6 «*Backtesting* de VaR y de *expected shortfall*»; Teoría del riesgo, cap. 19 «Teoría de riesgo coherente»

**Laboratorios**

- VaR frente a ES: arrastra la cola de la distribución y mira cómo el VaR casi no se mueve y el ES sí
- *Backtesting* en vivo: recorre dos años de pérdidas contra el VaR del banco, cuenta excepciones y mira en qué zona del semáforo queda

**Prácticas**

- Con la serie del VaR de la práctica anterior, programa en Python la prueba de Kupiec sobre una ventana móvil de 250 días. Qué observar: en qué meses el modelo pasa a zona amarilla y si coinciden con crisis conocidas

**La idea clave:** Una medida de riesgo vale lo que resiste su *backtesting*.

### 07. El motor de riesgo de mercado: sensibilidades, escenarios y revaluación

Cómo se calcula el riesgo de una cartera con opciones y bonos: griegas, escenarios de la curva y la revaluación masiva que hace un motor cada noche.

- Riesgo lineal y no lineal: por qué una opción no cabe en el VaR paramétrico
- Delta, gamma y vega como medidas de exposición, y la aproximación delta-gamma (la valoración está en Inversiones y en Finanzas cuantitativas)
- Riesgo de tasa en la cartera de negociación: DV01, duración y movimientos de la curva
- La arquitectura del motor: posiciones, *snapshot* de mercado, generador de escenarios, revaluación y agregación
- Revaluación completa a escala: miles de escenarios por miles de operaciones, repartidos en una malla de cálculo o en la nube
- Ejemplos del mercado: plataformas comerciales de riesgo y el motor abierto ORE (la arquitectura de un motor de valoración está en Finanzas cuantitativas)
- Riesgo de base, de liquidez de mercado y de concentración
- La matemática a fondo: Matemática del riesgo financiero, cap. 3 «VaR paramétrico: delta-normal y delta-gamma»; Matemática del riesgo financiero, cap. 4 «VaR histórico, filtrado y Monte Carlo»; Matemática financiera, cap. 12 «Duración, convexidad e inmunización»

**Laboratorios**

- Delta frente a revaluación completa: mueve el subyacente de una cartera con opciones y mira dónde se equivoca la aproximación lineal
- Curva de tasas: desplaza, empina o curva la curva y mira la pérdida de la cartera de bonos del banco
- Tamaño del lote: elige cuántas operaciones, cuántos escenarios y cuántos núcleos y mira si el VaR sale antes de que abra el mercado

**La idea clave:** Si la cartera no es lineal, la medida de riesgo tampoco puede serlo, y el costo de calcularla se paga en infraestructura.

### 08. Límites y alertas en tiempo real

Del límite escrito en una política al sistema que lo vigila en segundos: controles previos a la operación, monitoreo intradía y escalamiento.

- Tipos de límite: VaR, sensibilidades, pérdida máxima (*stop loss*), nocionales, contraparte y concentración
- Controles previos a la operación (*pre-trade*): rechazar antes de que la orden salga (las órdenes están en Sociedades de corretaje)
- Monitoreo intradía: eventos de operaciones y de precios que recalculan el consumo de cada límite
- La arquitectura de flujo de eventos: colas de mensajes y procesamiento continuo (a fondo en Sistemas distribuidos)
- Umbrales, alertas tempranas, excesos y escalamiento: quién recibe qué y en cuánto tiempo
- Falsas alarmas y alertas ignoradas: diseñar para que la alerta importante no se pierda
- Caso Knight Capital (2012): 45 minutos sin un límite que detuviera las órdenes

**Laboratorios**

- Monitor de límites: deja correr un día de operaciones del banco, mira cómo se consume cada límite en vivo y qué alerta salta al acercarse al 80 % y al 100 %
- Control previo: lanza órdenes contra los límites de una mesa y mira cuáles se rechazan, cuáles pasan con aviso y cuánto tarda el control
- Fatiga de alertas: baja o sube los umbrales y mira cuántas alertas llegan por día y cuántos excesos reales se escapan

**La idea clave:** Un límite que se revisa al día siguiente es un reporte, no un control: el control actúa antes o durante la operación.

## Parte 3 · Riesgo de crédito y modelos

Cuánto se pierde cuando los deudores no pagan, los motores que deciden a quién prestar y cuánto provisionar, y cómo se valida un modelo, también uno de aprendizaje automático.

### 09. PD, LGD, EAD, pérdida esperada y el motor de provisiones

Los tres parámetros del riesgo de crédito, cómo se combinan en la provisión que el banco reserva cada mes y el sistema que la calcula crédito por crédito.

- El riesgo de crédito como proceso: originar, seguir, cobrar y castigar (la operación está en Cómo funciona un banco)
- Probabilidad de incumplimiento (PD), pérdida dada el incumplimiento (LGD) y exposición al incumplimiento (EAD)
- La pérdida esperada: EL = PD × LGD × EAD
- Matrices de transición y tasas de incumplimiento por cosecha
- Provisiones por pérdida esperada (NIIF 9): las tres etapas, el aumento significativo del riesgo y la pérdida de toda la vida
- El motor de provisiones: datos de la cartera, curvas de PD, escenarios macro ponderados y asientos contables
- El cierre de mes: conciliar con contabilidad, explicar la variación y guardar la evidencia para el auditor
- La matemática a fondo: Matemática del riesgo financiero, cap. 9 «PD, LGD, EAD, pérdida esperada y matrices de migración»

**Laboratorios**

- Calculadora de pérdida esperada: mueve PD, LGD y EAD de diez créditos del banco y mira la provisión total
- NIIF 9: un crédito empeora mes a mes; mira cuándo pasa de etapa 1 a 2 y a 3, y cómo salta la provisión
- Cierre de mes: corre el motor de provisiones dos meses seguidos y mira la cascada que explica la variación (nuevos créditos, cambios de etapa, castigos, escenario)

**La idea clave:** La pérdida esperada se provisiona; es un costo del negocio, no una sorpresa, y cada peso tiene que poder explicarse.

### 10. *Scoring* de crédito y el motor de decisión

Del formulario a la respuesta en segundos: variables, regresión logística, punto de corte y el sistema que decide en línea.

- *Scoring* de originación y de comportamiento, y las calificaciones internas de empresas
- Preparar las variables: tramos, peso de la evidencia (WoE) y valor de información (IV)
- La regresión logística como modelo estándar y su traducción a puntos de la tarjeta de puntuación
- Discriminación (ROC, Gini, Kolmogórov-Smirnov) y calibración de la PD
- Punto de corte, tasa de aprobación y rentabilidad
- El motor de decisión: consulta al buró de crédito por API, reglas de política, puntuación y respuesta en línea
- Datos alternativos y *open banking* en la originación (el *open banking* está en Cómo funciona un banco)
- Equidad y explicabilidad: razones de rechazo y variables que no se pueden usar (a fondo en IA responsable)
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»; Modelos lineales, cap. 11 «Regresión logística y modelos lineales generalizados»

**Laboratorios**

- Tarjeta de puntuación: ajusta los puntos de cada variable de un solicitante y mira su puntuación, su PD y la decisión
- Punto de corte: mueve el corte sobre las distribuciones de buenos y malos y mira aprobación, morosidad y ganancia
- Solicitud en línea: envía una solicitud al motor de decisión y mira cada paso (buró, reglas, *score*, oferta) con su tiempo; luego haz caer el buró y mira qué decide el motor

**Prácticas**

- Con un conjunto público de solicitudes de crédito (por ejemplo, *German Credit* del repositorio de la UCI), ajusta una regresión logística en Python o R y calcula su Gini. Qué observar: qué variables tienen más valor de información y cuánto cambia el Gini en datos que el modelo no vio

**La idea clave:** Un *scoring* ordena bien, acierta en el nivel y decide en segundos, con las razones de cada decisión guardadas.

### 11. Pérdida inesperada, concentración y riesgo de contraparte

Por qué el capital de crédito depende de la correlación entre deudores, y qué cambia cuando el deudor es la contraparte de un derivado.

- De la pérdida esperada a la inesperada: la distribución de pérdidas de una cartera
- Correlación de incumplimientos: el modelo de un factor de Vasicek
- La fórmula de capital de Basilea IRB y el percentil 99,9 %
- Concentración por nombre y por sector, y el índice de Herfindahl
- Riesgo de contraparte en derivados: exposición futura, compensación (*netting*) y garantías
- CVA: el precio del riesgo de que la contraparte no pague, y por qué su cálculo es de los más pesados del banco
- Caso 2008: hipotecas correlacionadas y contrapartes que eran todas la misma apuesta
- La matemática a fondo: Matemática del riesgo financiero, cap. 12 «El modelo de un factor de Vasicek y la fórmula IRB de Basilea»; Matemática del riesgo financiero, cap. 13 «Modelos de cartera: CreditMetrics y CreditRisk+»; Matemática del riesgo financiero, cap. 14 «Riesgo de contraparte: exposición futura y CVA»

**Laboratorios**

- Modelo de Vasicek: mueve la correlación entre deudores y mira cómo se ensancha la cola de pérdidas con la misma pérdida esperada
- Concentración: reparte la cartera entre más o menos deudores y sectores y mira el capital que pide
- Exposición futura: simula la trayectoria de un *swap* con y sin garantías y mira el perfil de exposición esperada

**La idea clave:** El capital de crédito lo decide la correlación: muchos créditos pequeños que caen juntos son un crédito grande.

### 12. Modelos de aprendizaje automático, su validación y el riesgo de modelo

Árboles potenciados, redes y modelos que aprenden solos en crédito y fraude, y el gobierno que exige cualquier modelo: inventario, validación independiente y monitoreo.

- Dónde usa un banco el aprendizaje automático: *scoring*, alertas de fraude y de lavado, cobranza y previsión (la detección de fraude está en Cómo funciona un banco)
- Árboles potenciados frente a regresión logística: más poder de predicción, menos transparencia
- Explicar una decisión: importancia de variables, valores SHAP y razones de rechazo
- Riesgo de modelo: errores de diseño, de datos, de implementación y de uso
- El inventario de modelos y su clasificación por importancia
- Validación independiente: datos, desempeño, estabilidad (PSI), sesgo y réplica del código
- Monitoreo en producción: deriva de los datos y del desempeño, umbrales y recalibración (MLOps a fondo está en IA en producción; los modelos, en Aprendizaje automático)
- Regulación de modelos: guías de supervisores y la ley de IA de la Unión Europea
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»
- A fondo: Aprendizaje automático, cap. 7 «Árboles y ensambles: bosques y boosting»; Aprendizaje automático, cap. 11 «Interpretabilidad: explicar un modelo y una predicción»; IA en producción (MLOps), cap. 7 «Monitoreo: deriva de datos y de concepto»

**Laboratorios**

- Logística frente a árboles potenciados: entrena los dos sobre la misma cartera y mira el Gini, la calibración y la explicación de un rechazo
- Validación de un modelo: cambia la población de un *scoring* y mira cómo se degradan Gini, calibración y estabilidad, y cuándo salta la alerta de recalibración

**Prácticas**

- Con el conjunto *German Credit*, entrena en Python un modelo con `scikit-learn` o `xgboost`, calcula los valores SHAP con la biblioteca `shap` y el PSI entre dos mitades de la muestra. Qué observar: qué variables explican un rechazo concreto y si alguna podría ser discriminatoria

**La idea clave:** Todo número de riesgo sale de un modelo, y todo modelo necesita dueño, validación independiente, monitoreo y límites de uso, más cuanto menos se explica solo.

## Parte 4 · El balance: liquidez, tasas y cambio

Riesgos que nacen de la estructura del balance, medidos por los sistemas de gestión de activos y pasivos (ALM) y por los tableros de liquidez del día.

### 13. Riesgo de liquidez: brechas, LCR, NSFR y liquidez intradía

Un banco solvente puede quebrar en una semana, o en un día si los depósitos se van por una aplicación: cómo se mide y se vigila.

- Liquidez de fondeo y liquidez de mercado, y por qué se refuerzan en una crisis
- Brechas de liquidez por bandas de tiempo: contractuales y de comportamiento
- Depósitos estables y volátiles: modelar el comportamiento de los depositantes
- LCR: activos líquidos de alta calidad frente a las salidas netas de 30 días de estrés
- NSFR: fondeo estable disponible frente a fondeo estable requerido a un año
- Liquidez intradía: pagos en tiempo real, saldo en el banco central y el tablero que se mira cada hora
- Indicadores de alerta temprana y plan de contingencia
- Casos Northern Rock (2007) y la corrida de un banco regional en 2023: depósitos que se van por una aplicación
- La matemática a fondo: Matemática del riesgo financiero, cap. 16 «Riesgo de liquidez y de tasa en el balance: brechas, duración y valor económico»

**Laboratorios**

- Brechas de liquidez: mueve vencimientos de depósitos y créditos del banco y mira las bandas con brecha negativa
- Corrida simulada: elige qué tan rápido se van los depósitos y por qué canal y mira cuántas horas aguanta el colchón y cuándo el LCR cae bajo 100 %
- Tablero intradía: deja correr un día de pagos entrantes y salientes y mira el saldo en el banco central y la alerta cuando cruza el mínimo

**La idea clave:** La solvencia se mide en años; la liquidez, en días, y en la era de los pagos instantáneos, en horas.

### 14. Riesgo de tasa de interés en el balance y riesgo cambiario

Cómo una subida de tasas o una devaluación golpea el margen y el patrimonio del banco, y cómo lo simula un sistema de ALM.

- Riesgo de tasa en el libro bancario (IRRBB): reprecio, curva, base y opcionalidad
- Brechas de reprecio y la sensibilidad del margen financiero (NII)
- Sensibilidad del valor económico del patrimonio (EVE) y los escenarios regulatorios de tasas
- Prepagos y depósitos sin vencimiento: los supuestos que deciden el resultado
- El sistema de ALM: proyectar flujos de cada partida, simular escenarios y guardar los supuestos
- Riesgo cambiario directo e indirecto: posición abierta en divisas y deudores que cobran en una moneda y deben en otra
- Coberturas con derivados en el balance (los *swaps* y *forwards* están en Inversiones)
- La matemática a fondo: Matemática del riesgo financiero, cap. 16 «Riesgo de liquidez y de tasa en el balance: brechas, duración y valor económico»; Matemática financiera, cap. 12 «Duración, convexidad e inmunización»

**Laboratorios**

- NII frente a EVE: sube o baja la curva y mira cómo el mismo balance gana margen y pierde valor
- Posición en divisas: devalúa la moneda local y mira el efecto directo en el patrimonio y el indirecto en la cartera de créditos

**Prácticas**

- Arma en una hoja de cálculo o en Python el balance simplificado del banco del curso en bandas de reprecio y calcula el cambio del NII y del EVE ante un choque de +200 puntos básicos con la curva del Tesoro de FRED. Qué observar: que los dos indicadores pueden moverse en sentidos opuestos

**La idea clave:** Un balance siempre apuesta por algo sobre las tasas y las monedas; la gestión decide cuánto.

## Parte 5 · Riesgo operacional, tecnológico y ciber

Lo que falla dentro del banco: personas, procesos, sistemas, proveedores y ataques, y las plataformas que lo registran, lo miden y lo controlan.

### 15. Riesgo operacional: personas, procesos, sistemas y eventos externos

Fraudes, errores, caídas y desastres: cómo se registran en una plataforma de riesgo y cumplimiento, se miden y se controlan.

- La definición de Basilea y las siete categorías de eventos
- La base de datos de pérdidas: qué se registra, umbrales y recuperaciones
- Autoevaluación de riesgos y controles (RCSA), mapas de calor e indicadores clave de riesgo (KRI)
- Las plataformas de gobierno, riesgo y cumplimiento (GRC): ejemplos del mercado y qué conectan
- Medir con frecuencia y severidad: el enfoque de distribución de pérdidas (LDA)
- Automatizar controles: conciliaciones, segregación de funciones y monitoreo continuo
- Casos Barings y Société Générale (2008): controles que no estaban o no se miraron
- La matemática a fondo: Matemática del riesgo financiero, cap. 15 «Riesgo operacional: el enfoque de distribución de pérdidas»; Teoría del riesgo, cap. 7 «Teoría colectiva del riesgo»

**Laboratorios**

- Frecuencia y severidad: elige la frecuencia anual y la cola de la severidad y mira la distribución de pérdidas anuales y su percentil 99,9 %
- Mapa de calor: califica probabilidad e impacto de diez riesgos del banco, agrega controles manuales o automáticos y mira el riesgo residual

**Prácticas**

- Simula en Python o en una hoja de cálculo un año de pérdidas operacionales con frecuencia Poisson y severidad lognormal, diez mil veces. Qué observar: cuánto más grande es el percentil 99,9 % que la pérdida promedio

**La idea clave:** El riesgo operacional se reduce con controles, mejor si son automáticos, y se mide con eventos, no con precios.

### 16. Riesgo tecnológico, ciberriesgo y resiliencia operacional

Caídas de sistemas, ataques, proveedores de nube y cambios mal hechos como riesgo operacional: cómo se identifican, se cuantifican y se recuperan.

- El riesgo tecnológico dentro del operacional: disponibilidad, integridad, confidencialidad y cambio
- Inventario de activos, servicios críticos y sus dependencias
- Ciberriesgo: amenazas, vulnerabilidades y escenarios de ataque (la seguridad a fondo está en Seguridad informática)
- Cuantificar el ciberriesgo: escenarios de frecuencia y pérdida (FAIR) en lugar de colores
- Terceros y nube: concentración en pocos proveedores y la falla de una actualización de seguridad en 2024 que detuvo bancos y aerolíneas
- Continuidad y recuperación: RTO, RPO, sitios alternos y pruebas reales
- Resiliencia operacional como regulación: la ley DORA de la Unión Europea y los marcos de los supervisores
- Caso Knight Capital (2012): un despliegue a medias que costó 440 millones de dólares en 45 minutos
- La matemática a fondo: Matemática del riesgo financiero, cap. 15 «Riesgo operacional: el enfoque de distribución de pérdidas»

**Laboratorios**

- Mapa de dependencias: apaga un servicio (la nube, el *core*, el proveedor de tarjetas) y mira qué servicios del banco caen en cascada y cuánto tardan en volver
- Cuantificar un escenario: elige la frecuencia de un ataque de *ransomware*, los días de caída y el costo por hora y mira la pérdida anual esperada y su cola
- RTO y RPO: elige cada cuánto se respalda y cuánto tarda la recuperación de un sistema y mira cuántas operaciones se pierden y cuántas horas sin servicio quedan

**Prácticas**

- Busca en la base pública del NIST (NVD) las vulnerabilidades críticas del último mes de un programa muy usado y su puntuación CVSS. Qué observar: cuántos días pasan entre la publicación y el parche, y qué servicios de un banco quedarían expuestos en ese tiempo

**La idea clave:** La tecnología es hoy la mayor fuente de riesgo operacional: se gestiona con inventario, escenarios cuantificados y recuperaciones probadas.

## Parte 6 · Capital, estrés y reporte regulatorio

El capital que cubre todo lo anterior, los escenarios que lo ponen a prueba y los reportes que salen, cada vez más automáticos, hacia el directorio y el supervisor.

### 17. Basilea y el capital regulatorio

Activos ponderados por riesgo, ratios de capital, colchones y apalancamiento: el número que dice si el banco puede seguir operando, y el cálculo que lo produce.

- Para qué sirve el capital: absorber la pérdida inesperada
- De Basilea I a Basilea III: qué falló en cada versión
- Los tres pilares: requerimientos mínimos, supervisión y disciplina de mercado
- Activos ponderados por riesgo de crédito, mercado y operacional: métodos estándar e internos
- Calidad del capital (CET1, adicional y nivel 2), colchones e índice de apalancamiento
- El motor de capital: tomar las exposiciones del almacén de datos, aplicar las reglas y producir los ratios
- Capital económico y rentabilidad ajustada por riesgo (RAROC)
- La matemática a fondo: Matemática del riesgo financiero, cap. 12 «El modelo de un factor de Vasicek y la fórmula IRB de Basilea»; Matemática del riesgo financiero, cap. 17 «Agregación de riesgos y asignación de capital»

**Laboratorios**

- Calculadora de capital: arma la cartera del banco, mira los activos ponderados por riesgo y si cumple cada ratio con sus colchones
- RAROC: cambia la tasa, la PD y el capital de un crédito y mira si crea o destruye valor

**La idea clave:** El capital es lo que separa una mala racha de una quiebra, y se asigna donde rinde más por unidad de riesgo.

### 18. Pruebas de estrés y escenarios

Qué le pasa al banco en una recesión severa, qué escenario lo quebraría y cómo se encadenan los modelos para responderlo.

- Por qué el VaR no basta: escenarios que nunca están en los datos recientes
- Análisis de sensibilidad, escenarios históricos y escenarios hipotéticos
- Del escenario macro a los parámetros de riesgo: modelos satélite de desempleo, PD, tasas y tipo de cambio
- Proyectar el balance, las pérdidas y el capital a tres años
- La cadena de modelos como sistema: entradas, versiones, ejecuciones y trazabilidad de cada resultado
- Pruebas de estrés inversas: buscar el escenario que rompe al banco
- Las pruebas de estrés supervisoras y cómo se usan sus resultados
- La matemática a fondo: Matemática del riesgo financiero, cap. 18 «Pruebas de estrés: escenarios, modelos satélite y estrés inverso»

**Laboratorios**

- Escenario macro: mueve desempleo, tasas y tipo de cambio y mira cómo bajan las ganancias y el ratio de capital del banco año a año
- Estrés inverso: busca la combinación de choques que lleva el capital por debajo del mínimo

**Prácticas**

- Descarga de la Reserva Federal de EE. UU. los escenarios públicos de su prueba de estrés anual y grafica en Python o en una hoja de cálculo el desempleo y las tasas del escenario severo. Qué observar: qué tan lejos llega cada variable respecto de la peor crisis reciente

**La idea clave:** Preguntar qué te rompería es más útil que estimar qué tan probable es.

### 19. *Regtech*, reportes regulatorios automatizados y el tablero del directorio

Cómo sale el riesgo del banco hacia el supervisor y el directorio: formatos, taxonomías, automatización, controles, comités y cultura de riesgos.

- El mapa de reportes: regulatorios, de gestión y públicos (Pilar 3)
- Formatos y taxonomías: XBRL, plantillas del supervisor y validaciones automáticas
- La tubería de reporte: del almacén de datos al archivo enviado, con controles y aprobaciones en cada paso
- Automatizar sin perder control: conciliaciones, pistas de auditoría y reportes que se regeneran
- *Suptech*: supervisores que reciben datos granulares en lugar de reportes
- El tablero de riesgos para el directorio: pocos indicadores, límites y tendencias; comités y escalamiento
- Cultura de riesgos e incentivos: lo que enseñan 2008 y los casos de operadores no autorizados
- El banco del curso de punta a punta: todos sus riesgos en un solo informe

**Laboratorios**

- Tubería de reporte: arma el reporte de capital del banco paso a paso, siembra un dato roto en un sistema fuente y mira en qué validación se detiene y qué pasaría si se envía
- Tablero de riesgos: elige qué indicadores ve el directorio, mueve un mes de estrés y mira qué alertas saltan y a quién escalan

**Prácticas**

- Abre un informe público de Pilar 3 de un banco grande listado y localiza su ratio CET1, sus activos ponderados por riesgo y su LCR; luego busca en el visor de la SEC (EDGAR) los datos XBRL de un banco estadounidense. Qué observar: qué datos vienen etiquetados para leerse por máquina y cuáles solo en texto

**La idea clave:** Un reporte regulatorio es el último eslabón de una cadena de datos: se automatiza para que salga a tiempo y se controla para que diga la verdad.
