# Informe del equipo: vecindario

Integrantes: Lucia Calderon Perdomo, Sebastian Bernal Payan, Durley Avalo Triana, Juan Jose Vargas

## 1. El mundo

El vecindario es un acertijo de lógica. Hay unas casas en fila, en cada una vive una persona con una mascota (en los niveles 2 y 3 también tienen color), y unas pistas dicen cosas como «Aurelio vive en la casa 3» o «el conejo vive justo a la izquierda del perro». Lo que hay que averiguar es quién tiene el conejo.

Un **estado** es un reparto a medias: la casa que le hemos dado hasta ahora a cada cosa. En el código es un diccionario `{"casa": {cosa: k}}`, y por dentro las casas se numeran desde 0.

Una **decisión** es ubicar la siguiente cosa en una casa. Las cosas se deciden siempre en el mismo orden (en el nivel 1: conejo, perro, gato, Aurelio, Bárbara, Celmira) y en el código la decisión es una tupla `(cosa, k)`.

El mundo tiene dos clases de reglas. Primero, cada casa tiene a lo más una cosa de cada categoría, así que `opciones` nunca ofrece una casa que otra de la misma categoría ya ocupó. Segundo, las pistas: `viola` mira si el reparto actual, aunque esté incompleto, rompe alguna pista que ya se pueda evaluar, y `completo` dice si ya está todo ubicado.

El nivel 1 tiene 3 casas, 6 cosas y estas cuatro pistas:

1. Aurelio vive en la casa 3.
2. El gato vive al lado de Celmira.
3. El conejo vive justo a la izquierda del perro.
4. El gato vive justo a la izquierda del conejo.

Un ejemplo. Con el estado `{"casa": {"conejo": 1, "perro": 2}}` (conejo en la casa 2, perro en la 3), la decisión `("gato", 0)`, o sea el gato en la casa 1, no rompe ninguna pista y el agente avanza (evento 10 de la traza). En cambio, con el conejo en la casa 1 y el perro en la 2, la decisión `("gato", 2)`, el gato en la casa 3, rompe la pista 4, porque el gato tendría que vivir en la casa 0, que no existe. Ese es el tropiezo del evento 3.

## 2. El árbol a mano

![Árbol del nivel 1](arbol_nivel1.jpg)

Nodos sin contar la raíz: 10. Pasos de la generación 2 en el nivel 1: 10. Equis dibujadas: 8. Tropiezos de la generación 2 en el nivel 1: 8.

La caja «Solución» no la contamos como nodo, porque solo marca dónde apareció la respuesta (el conejo es de Celmira). Estas son las 8 equis y la pista que rompe cada una:

|Decisión que tropieza|Pista que rompe|
|---|---|
|Gato 3 (con conejo 1 y perro 2)|El gato vive justo a la izquierda del conejo|
|Perro 3 (con conejo 1)|El conejo vive justo a la izquierda del perro|
|Perro 1 (con conejo 2)|El conejo vive justo a la izquierda del perro|
|Aurelio 1|Aurelio vive en la casa 3|
|Aurelio 2|Aurelio vive en la casa 3|
|Celmira 1 (con Bárbara 2 y gato 1)|El gato vive al lado de Celmira|
|Perro 1 (con conejo 3)|El conejo vive justo a la izquierda del perro|
|Perro 2 (con conejo 3)|El conejo vive justo a la izquierda del perro|

## 3. Las reglas

Una regla de poda es una implicación: si se cumple la condición, la decisión no lleva a ninguna solución y se descarta sin explorar lo que hay debajo. Por eso el argumento de que es verdadera es lo importante.

**Regla 1.** Si una pista dice que X vive a la izquierda de Y (justo a la izquierda o simplemente más a la izquierda), y la decisión pone a X en la última casa o a Y en la primera, entonces esa decisión no lleva a ninguna solución.

Por qué es verdadera: que X esté a la izquierda de Y obliga a que la casa de X sea menor que la de Y. Si X está en la última casa, Y tendría que estar en una casa que no existe, y si Y está en la primera, X tendría que estar antes de la primera. Esto se saca solo de la pista y del número de casas, sin haber ubicado a nadie más, y por eso `viola` no lo ve: la otra cosa de la pista todavía no tiene casa.

**Regla 2.** Si, después de aplicar la decisión, hay una pista que nombra a una cosa sin ubicar, y en cada una de las casas que todavía le quedan libres a esa cosa la pista se rompe, entonces esa decisión no lleva a ninguna solución.

Por qué es verdadera: esa cosa tiene que terminar en alguna de las casas que su categoría no ha ocupado. Si en todas ellas la pista queda rota (con la otra cosa de la pista ya ubicada), no hay forma de completar el reparto sin romperla. Si la otra cosa tampoco está ubicada, `cumple` responde «todavía no se sabe» y la regla no actúa, así que nunca descarta de más.

Lo que mostró `probar_regla.py` (podas / pasos que evita / tropiezos que evita). El veredicto fue «bien» en los cuatro niveles y ninguna regla descartó una solución:

|Nivel|Regla 1|Regla 2|Todas juntas|
|---|---|---|---|
|1|3 / 3 / 5|5 / 4 / 7|5 / 4 / 7|
|2|9 / 15 / 21|16 / 28 / 34|17 / 28 / 35|
|3|120 / 140 / 218|113 / 275 / 319|119 / 275 / 325|
|4|2487 / 4176 / 11055|2013 / 4924 / 12010|2462 / 4924 / 12459|

## 4. La tabla

```
nivel  generacion                   soluciones    pasos  tropiezos   deduce   poda
1      Generación 1 · a ciegas               1      105         35        0      0
1      Generación 2 · con hilo               1       10          8        0      0
1      Generación 3 · vecindario             1        6          1        0      5
2      Generación 1 · a ciegas               1      645        215        0      0
2      Generación 2 · con hilo               1       51         40        0      0
2      Generación 3 · vecindario             1       23          5        0     17
3      Generación 1 · a ciegas               1    38464      13823        0      0
3      Generación 2 · con hilo               1      361        335        0      0
3      Generación 3 · vecindario             1       86         10        0    119
4      Generación 1 · a ciegas               1  4719325    1727999        0      0
4      Generación 2 · con hilo               1     6918      13715        0      0
4      Generación 3 · vecindario             1     1994       1256        0   2462
```

Las tres generaciones encuentran la misma única solución en cada nivel, y lo que cambia es el trabajo que hacen. Pasar de la generación 1 a la 2 (preguntar después de cada decisión en vez de solo al final) baja el nivel 3 de 38.464 a 361 pasos. La generación 3 descarta decisiones antes de explorarlas y deja el nivel 3 en 86 pasos y apenas 10 tropiezos, contra 361 y 335 de la generación 2. La columna «deduce» es 0 porque nuestras reglas solo miran el estado y la decisión, y «poda» cuenta las veces que una regla descartó una decisión.

## 5. Lo que salió mal

Nuestra primera generación 3 tenía dos reglas que no hacían nada. Nos dimos cuenta porque la tabla daba exactamente los mismos números que la generación 2 (361 pasos y 335 tropiezos en el nivel 3, con poda 0), y `probar_regla.py` respondía «no se usó» para las dos. Al revisar el código vimos que las reglas comparaban texto, por ejemplo `decision == "Bárbara en casa 1"` y `"gato en casa 1" in estado`, pero `decision` es una tupla `(cosa, k)` y `estado` es un diccionario `{"casa": {...}}`, así que la condición nunca se cumplía. Python no avisaba, porque la regla simplemente devolvía `False`.

Al reescribirlas con los tipos correctos aparecieron dos problemas más. La regla 1 («Bárbara no puede vivir con su gato») era falsa: ninguna pista dice eso, y en la solución del nivel 1 Bárbara y el gato viven juntos en la casa 1, así que el probador la marcó como falsa en los niveles 1 y 3 porque descartaba la solución. La regla 2 («el perro y el gato no comparten casa») era verdadera pero inútil, porque `opciones` ya no ofrece una casa ocupada por otra mascota.

Las cambiamos por las dos reglas de la sección 3, que salen de las pistas, y comprobamos con el probador en los cuatro niveles que son verdaderas. Aprendimos que «no se usó» es una señal de error y no de que todo va bien. Usamos IA para diagnosticar este error, y está anotado en nuestras bitácoras.