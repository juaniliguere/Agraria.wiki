**# 1.1 Objetivo**
El objetivo de este proyecto es desarrollar un videojuego de simulación de granja en 2D, en el cual
el jugador comienza con una pequeña parcela de tierra y debe expandirla progresivamente
mediante la gestión de recursos.
Durante la partida, el jugador podrá preparar el terreno, sembrar distintos cultivos, esperar su
crecimiento, cosecharlos y venderlos para obtener dinero. Con el progreso, podrá desbloquear
nuevas zonas, acceder a cultivos de mayor valor, mejorar herramientas y adquirir mejoras que
incrementen la productividad de su granja.
El diseño del juego se basa en un sistema de progresión continua, donde el avance del jugador
depende de la toma de decisiones y la correcta administración de los recursos disponibles.
El videojuego será desarrollado en lenguaje Java utilizando el framework LibGDX, mediante los
entornos de desarrollo Eclipse o IntelliJ IDEA.

**# 1.2 Alcance**
El proyecto abarcará el desarrollo de un videojuego de simulación de granja en 2D, en el cual el
jugador comenzará con una pequeña parcela de tierra y un capital inicial limitado. A partir de ese
momento deberá administrar correctamente sus recursos para hacer crecer su granja, obteniendo
mejores cultivos, desbloqueando nuevas zonas y adquiriendo mejoras que le permitan aumentar
su producción.
El alcance del proyecto comprende el desarrollo de los siguientes sistemas:

_## Sistema de Terreno_

El jugador comenzará con un terreno reducido que será el punto de partida para desarrollar su
granja. Inicialmente dispondrá de una cantidad limitada de parcelas cultivables, por lo que deberá
administrar cuidadosamente el espacio disponible.
Cada parcela podrá prepararse para la siembra y utilizarse para cultivar diferentes especies
vegetales. Una vez cosechados los cultivos, las parcelas volverán a quedar disponibles para
iniciar un nuevo ciclo de producción.
A medida que el jugador progrese, podrá ampliar la superficie cultivable de su granja. La
expansión del terreno requerirá cumplir determinados requisitos, como alcanzar un nivel mínimo,
disponer del dinero suficiente o completar determinados objetivos. De esta manera, el crecimiento
de la granja será gradual y acompañará el progreso del jugador durante toda la partida.

_## Sistema de Cultivos_

El jugador podrá comprar semillas en la tienda utilizando el dinero obtenido por la venta de sus
cosechas. Cada semilla corresponderá a un cultivo diferente y contará con un precio de compra,
un tiempo de crecimiento determinado y un precio de venta propio.
Los cultivos estarán distribuidos según la zona en la que puedan sembrarse. En la zona inicial
estarán disponibles especies básicas, como trigo, zanahoria y papa. Conforme el jugador
desbloquee nuevas zonas, tendrá acceso a cultivos más rentables, como tomate, calabaza,
sandía, mango y otras especies que podrán incorporarse durante el desarrollo.
Cada cultivo atravesará cuatro etapas de crecimiento:
● Semilla.
● Brote.
● Planta en crecimiento.
● Planta lista para cosechar.
El tiempo necesario para completar estas etapas variará según el cultivo, haciendo que algunos
sean rápidos de producir pero menos rentables, mientras que otros requerirán una mayor espera a
cambio de generar mayores ganancias.
Una vez alcanzada la etapa final, el cultivo podrá cosecharse para almacenarlo en el inventario y
venderlo posteriormente.

_## Sistema de Tiempo_

El sistema de tiempo define un ciclo interno basado en la equivalencia de 1 segundo real igual a
10 minutos dentro del juego. Este sistema controla el avance del día, compuesto por franjas
horarias de mañana, tarde y noche.
El tiempo avanza de forma continua durante la partida y es la base de sincronización para todas
las mecánicas del juego.
Los cultivos progresan de manera automática en función del tiempo transcurrido dentro del
sistema. Al dormir, el tiempo avanza directamente al día siguiente, acelerando la simulación de los
procesos activos, como los mismos cultivos o el stock de la tienda.
Las estaciones del año cambian cada 90 días dentro del juego, modificando el comportamiento de
los cultivos y la disponibilidad de ciertos productos.

_## Sistema de Estaciones_

El juego contará con cuatro estaciones: primavera, verano, otoño e invierno.
Cada estación afecta directamente el rendimiento de los cultivos, modificando su tiempo de
crecimiento y su rentabilidad según su tipo.
Algunos cultivos presentarán un crecimiento más rápido en determinadas estaciones, mientras
que otros verán reducido su rendimiento o podrán quedar temporalmente inhabilitados.
Además, las estaciones influirán en la disponibilidad de semillas dentro de la tienda,
condicionando el stock de productos y obligando al jugador a adaptar su estrategia de producción
según la estación vigente.

_## Sistema Económico_

El sistema económico regula la progresión del jugador dentro del juego.
El jugador obtiene dinero principalmente mediante la venta de cultivos cosechados. Estos ingresos
pueden ser reinvertidos en la compra de semillas, herramientas, mejoras, ampliación del terreno y
desbloqueo de nuevas zonas.
Cada cultivo posee un costo de adquisición y un valor de venta distinto, lo que genera decisiones
estratégicas basadas en el riesgo y la rentabilidad de cada inversión.
La tienda cuenta con un sistema de stock dinámico que se actualiza cada cierto número de días
del juego. Esto provoca variaciones en la disponibilidad de productos, incentivando la planificación
y la toma de decisiones en el momento de compra.
Una correcta administración de los recursos económicos es clave para la progresión y el
desbloqueo de contenido avanzado.

_## Sistema de Energía_

El sistema de energía limita la cantidad de acciones que el jugador puede realizar durante cada
jornada, incorporando un componente de gestión adicional en la progresión del juego.
Cada acción del jugador, como la preparación del terreno, la siembra, la cosecha o el uso de
herramientas, consume una cantidad determinada de energía.
La energía se recupera completamente al finalizar la jornada mediante el descanso.
Adicionalmente, el sistema contempla una regeneración pasiva mínima durante el transcurso del
tiempo de juego, permitiendo una recuperación gradual limitada.
Este sistema introduce una restricción progresiva en las acciones del jugador, incentivando la
planificación de actividades durante cada día.
Este sistema se considera opcional dentro del alcance del proyecto y su implementación
dependerá de la disponibilidad de tiempo durante las etapas finales del desarrollo.

_## Sistema de Objetivos_

El juego contará con un sistema de objetivos diseñado para acompañar al jugador durante toda la
partida.
Los primeros objetivos funcionarán como un tutorial progresivo, permitiendo aprender las
mecánicas principales mientras se juega. En lugar de mostrar únicamente instrucciones, el
jugador aprenderá realizando acciones sencillas, como preparar el terreno, comprar semillas,
plantar sus primeros cultivos, cosechar la producción y venderla.
Algunos ejemplos de estos primeros objetivos serán:
● Preparar la primera parcela.
● Comprar semillas.
● Plantar 3 zanahorias.
● Cosechar 3 zanahorias.
● Vender la primera cosecha.
● Comprar una nueva semilla.
A medida que el jugador avance, los objetivos incrementarán su dificultad e incluirán desafíos
como alcanzar una determinada cantidad de dinero, cosechar una cantidad específica de cultivos,
subir de nivel, desbloquear nuevas zonas, ampliar el terreno de cultivo o adquirir determinadas
mejoras.
Además de servir como guía para el jugador, completar estos objetivos otorgará recompensas
como experiencia, dinero u otros beneficios.

_## Sistema de Niveles_

El jugador obtiene experiencia al realizar acciones relacionadas con la administración de la granja,
como sembrar, cosechar y vender productos.
La experiencia acumulada permite progresar a través de distintos niveles de agricultor.
Los niveles definidos son:
● Novato
● Aprendiz
● Intermedio
● Avanzado
● Experto
Cada nivel alcanzado otorga mejoras que impactan directamente en la progresión del juego, como
aumento en la velocidad de crecimiento de los cultivos, mejora en los precios de venta, acceso a
nuevas zonas y desbloqueo de semillas y herramientas avanzadas.
Este sistema actúa como mecanismo de progresión general, incentivando la continuidad del
jugador mediante recompensas escalonadas por actividad.

_## Sistema de Zonas_

El mundo del juego está dividido en distintas zonas, cada una con una ambientación visual propia
y cultivos específicos.
Todas las zonas mantienen las mismas mecánicas base de juego, centradas en la preparación del
terreno, siembra, crecimiento y cosecha.
Cada zona introduce cultivos exclusivos con mayor valor económico en comparación con las
zonas anteriores, incentivando la progresión del jugador.
El acceso a nuevas zonas está condicionado por requisitos como nivel del jugador, cantidad de
dinero disponible y cumplimiento de objetivos específicos.
Las zonas desbloqueadas pueden ser seleccionadas mediante una estación de viaje ubicada en la
granja principal. Este sistema presenta una interfaz donde el jugador visualiza las zonas
disponibles, las bloqueadas y sus respectivos requisitos de desbloqueo.

_## Sistema de Herramientas y Mejoras_

Con el objetivo de optimizar el desarrollo de la granja, el jugador podrá adquirir diferentes
herramientas y mejoras que facilitarán la producción.
Entre las mejoras previstas se encuentran fertilizantes que reduzcan el tiempo de crecimiento de
los cultivos, aceleradores de cultivo, semillas especiales de mayor rentabilidad, ampliaciones del
inventario y otras mejoras destinadas a incrementar la eficiencia de la producción.
Estas herramientas podrán adquirirse utilizando el dinero obtenido durante la partida y se irán
desbloqueando progresivamente conforme avance el jugador.

**_## Alcance Final_**

Como resultado del desarrollo, se espera obtener un videojuego de simulación de granja en 2D
completamente funcional, en el que el jugador pueda comenzar con una pequeña parcela de tierra
y hacerla crecer progresivamente mediante la administración de recursos, el cultivo de diferentes
especies vegetales, la compra de mejoras y el desbloqueo de nuevas zonas.
Como alcance mínimo, el videojuego incluirá los sistemas fundamentales para garantizar una
experiencia de juego completa: terreno, cultivos, tiempo, economía, niveles, inventario, tienda y al
menos 1 zona desbloqueable.
Como alcance máximo, se buscará incorporar funcionalidades adicionales que amplíen la
experiencia del jugador, entre ellas el sistema de estaciones, energía, objetivos, herramientas y
mejoras especiales, expansión del terreno, stock dinámico de la tienda y otras características
complementarias que resulten viables según el tiempo disponible para el desarrollo del proyecto.
De esta manera, se garantiza la obtención de un videojuego funcional con las mecánicas
principales implementadas, dejando las características complementarias sujetas al avance del
desarrollo y a los tiempos establecidos para la realización del trabajo final.

**# 2 DESCRIPCIÓN DE LA PROPUESTA**
El proyecto consiste en el desarrollo de un videojuego de simulación de granja en 2D, donde el
jugador gestiona recursos para expandir progresivamente su granja y desbloquear nuevo
contenido.
El juego se centra en la planificación, la administración de recursos y la optimización de la
producción agrícola, alejándose de mecánicas de acción y priorizando una experiencia de
progresión constante.
El proyecto está inspirado principalmente en Stardew Valley, adaptando sus mecánicas a un
alcance reducido y adecuado para un desarrollo académico.
El jugador inicia con una pequeña parcela de tierra y debe transformarla en una granja productiva
mediante el cultivo, la venta de recursos y la reinversión de ganancias.
El progreso no se basa en una historia lineal, sino en la evolución del jugador a través de sistemas
de experiencia, niveles y desbloqueo de zonas.
La dificultad aumenta de forma progresiva, comenzando con cultivos básicos y recursos limitados,
y evolucionando hacia una gestión más compleja con múltiples cultivos, mejoras y decisiones
estratégicas.

**## Mecánicas principales**

● Preparación del terreno
● Compra y siembra de semillas
● Crecimiento y cosecha de cultivos
● Sistema de venta y economía
● Sistema de niveles y experiencia
● Desbloqueo de zonas progresivas
● Sistema de estaciones con impacto en cultivos
● Sistema de mejoras y herramientas

**# 2.1 Tácticas de trabajo**
Para el desarrollo del videojuego se seguirá una metodología de trabajo organizada por etapas,
permitiendo avanzar de forma progresiva y verificar el correcto funcionamiento de cada sistema
antes de incorporar nuevas funcionalidades. Esta forma de trabajo facilitará la detección de
errores, la organización del código y la integración de todos los componentes del proyecto.
En una primera instancia se realizará una investigación sobre el framework LibGDX, con el
objetivo de conocer las herramientas que ofrece para el desarrollo de videojuegos 2D. Se
estudiará el manejo de ventanas, gráficos, sprites, animaciones, mapas, entradas del usuario,
administración de recursos y demás funcionalidades necesarias para implementar las mecánicas
previstas. Asimismo, para la creación de los mapas se utilizará Tiled Map Editor, una herramienta
especializada en el diseño de escenarios mediante mosaicos (tiles), que permitirá desarrollar de
forma organizada las distintas zonas del juego, ubicar edificios, áreas de cultivo y demás
elementos interactivos. Posteriormente, los mapas serán integrados al proyecto utilizando las
herramientas proporcionadas por LibGDX.
Posteriormente se diseñará la arquitectura general del programa, definiendo la estructura del
proyecto, la organización de los paquetes y la comunicación entre los distintos sistemas. Se
buscará desarrollar un código ordenado, modular y escalable que facilite futuras modificaciones y
la incorporación de nuevas funcionalidades.
Una vez establecida la arquitectura, se definirán las entidades principales del juego, como el
jugador, los cultivos, las semillas, las herramientas, las zonas, el inventario, la tienda y los distintos
sistemas que conforman el funcionamiento de la granja.
A continuación se implementará el movimiento del personaje, permitiendo recorrer libremente el
mapa e interactuar con los diferentes elementos del escenario. Paralelamente se desarrollará el
sistema de colisiones para impedir que el jugador atraviese edificios, árboles, rocas y otros objetos
sólidos, además de detectar la interacción con parcelas de cultivo, tiendas, la estación de tren y
demás elementos interactivos.
Definidas las bases del proyecto, se comenzará con la implementación de las mecánicas
principales del videojuego. Entre ellas se encuentran el sistema de terreno cultivable, la
preparación del suelo, la compra de semillas, la siembra, el crecimiento de los cultivos, la
cosecha, el inventario, el sistema económico, el sistema de tiempo, las estaciones del año, la
experiencia, los niveles, el desbloqueo de nuevas zonas y el sistema de viaje mediante tren.
Finalizada la implementación de las mecánicas principales, se integrarán los recursos gráficos del
videojuego, incluyendo mapas, sprites, animaciones, íconos e interfaz de usuario, procurando
mantener una estética uniforme y una experiencia visual clara para el jugador. Posteriormente se incorporarán los efectos de sonido y la música ambiental, buscando acompañar las distintas
acciones del jugador y mejorar la inmersión durante la partida.
Durante todo el proceso de desarrollo se realizarán pruebas de funcionamiento de manera
continua para detectar posibles errores, corregir inconvenientes y optimizar el rendimiento general
del videojuego antes de la entrega final.
Las tareas se distribuirán entre los integrantes de acuerdo con las fortalezas y preferencias de
cada uno. Una posible organización será la siguiente:
● Integrante 1: desarrollo del movimiento del personaje, sistema de colisiones, interacción
con el entorno, sistema de terreno cultivable y mecánicas relacionadas con la preparación
del suelo, la siembra, el crecimiento y la cosecha de los cultivos.
● Integrante 2: implementación del sistema económico, inventario, compra y venta de
productos, sistema de experiencia y niveles, estaciones del año, desbloqueo de zonas y
sistema de viaje mediante tren.
● Integrante 3: diseño e integración de los recursos gráficos (sprites, mapas, animaciones e
interfaz de usuario), incorporación de efectos de sonido y música ambiental, realización de
pruebas de funcionamiento, e integración final de todos los sistemas del videojuego.

**# 2.2 Gráficos o bocetos ilustrativos**

_## Aspecto gráfico_

El videojuego utiliza un estilo gráfico 2D de pixel art de alta definición (HD Pixel Art), inspirado en
la estética de los videojuegos de simulación y aventura rural, especialmente en títulos como
Stardew Valley. Los escenarios y personajes presentan una apariencia detallada y acogedora, con
una paleta de colores cálida y natural, predominando los tonos verdes, marrones, azules y
amarillos. El sombreado se realiza mediante múltiples tonalidades por color, generando mayor
profundidad y volumen sin perder la esencia del pixel art clásico.
La perspectiva empleada es una vista cenital oblicua (top-down), también conocida como
perspectiva de tres cuartos (three-quarter view), característica de los videojuegos de simulación,
exploración y gestión. Los escenarios se representan mediante una proyección ortográfica, sin
perspectiva tridimensional real, lo que permite visualizar simultáneamente al personaje, los objetos
interactivos y el entorno de manera clara y ordenada.
El estilo artístico combina las característic 0as del pixel art clásico de 16 bits con un mayor nivel
de detalle y definición, incorporando sprites cuidadosamente animados, vegetación abundante,
efectos ambientales y escenarios ricos en elementos decorativos. La iluminación y el uso del color
buscan transmitir una atmósfera tranquila y agradable, reforzando la sensación de un mundo vivo
y natural. Este enfoque artístico pretende evocar la estética nostálgica de los videojuegos
independientes modernos inspirados en las consolas de los años noventa, manteniendo una
identidad visual coherente, cálida y fácilmente reconocible.

Figura 1. Menú principal.

Figura 2. Personaje.

Página 10 de 16

Figura 3. Zonas.

Figura 3. 1 Zona inicial

Figura 3. 2 Zona Oasis del Desierto

Figura 3. 3 Zona Monte Nevado

Figura 4. Las 4 etapas de un cultivo.

Figura 4. 1 Frutilla

Figura 4. 2 Papa

Figura 4. 3 Arándano

Figura 5. Tienda

Figura 6. Tren

**# 2.3 ASPECTOS A TENER EN CUENTA**
Durante el desarrollo del videojuego se contemplarán diversos aspectos relacionados con la
experiencia del jugador y la facilidad de uso de la aplicación.

_## Controles del juego_

El desplazamiento del personaje se realizará mediante el teclado utilizando las teclas W, A, S y D
o, alternativamente, las flechas de dirección. Las interacciones con los distintos elementos del
entorno (parcelas, tienda, estación de tren, inventario, entre otros) se efectuarán mediante una
tecla de acción, permitiendo una jugabilidad simple e intuitiva.

_## Configuración_

El videojuego dispondrá de un menú de configuración desde el cual el jugador podrá personalizar
distintos parámetros, entre ellos:
● Activar o desactivar la música de fondo.
● Regular el volumen de la música.
● Regular el volumen de los efectos de sonido.
● Activar o desactivar el modo pantalla completa.
● Pausar o reanudar la partida.

_## Interfaz de usuario_

La interfaz buscará ser clara, sencilla e intuitiva, mostrando únicamente la información necesaria
durante la partida. Entre los elementos principales se incluirán:
● Barra de dinero disponible.
● Nivel del jugador y experiencia.
● Hora y día del juego.
● Estación del año actual.
● Inventario.
● Acceso al menú de pausa y configuración.

_## Accesibilidad y usabilidad_

Se procurará que los menús sean de fácil navegación, con textos legibles, botones claramente
identificados y una distribución de los elementos que facilite la interacción del usuario durante toda
la experiencia de juego.


**# 3 APORTES**
El principal aporte del proyecto consiste en la implementación de un sistema de interacción entre
cultivos, donde determinadas especies generan beneficios o desventajas al cultivarse próximas
entre sí. Este mecanismo introduce una capa estratégica adicional, incentivando la planificación
de la distribución de las parcelas y evitando que la decisión del jugador se base únicamente en la
rentabilidad de cada cultivo.
Asimismo, el juego incorporará un sistema climático dinámico complementario a las estaciones del
año. Además de los cambios estacionales, podrán producirse fenómenos climáticos como lluvias,
tormentas, heladas u olas de calor, los cuales afectarán el crecimiento y rendimiento de los
cultivos. Esto obligará al jugador a adaptar continuamente sus decisiones de producción según las
condiciones ambientales presentes.
Estas mecánicas buscan enriquecer la experiencia de juego mediante sistemas que fomenten la
planificación, la adaptación y la toma de decisiones estratégicas, diferenciando al proyecto de
otros simuladores de granja centrados únicamente en la progresión económica.
