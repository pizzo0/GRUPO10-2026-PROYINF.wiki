# Estimación

Se utilizó la siguiente escala de estimación:

- `1`: Regalado de hacer
- `2`: Muy fácil  
- `3`: Fácil  
- `4`: Medio  
- `5`: Difícil  
- `6`: Muy difícil  
- `7`: Epico

Y obtuvimos lo siguiente:

| HU | Story Points |
|----|--------------|
| HU13 | 4 |
| HU14 | 5 |
| HU15 | 4 |
| HU16 | 6 |
| HU17 | 5 |

Notar que, a pesar de haber varios en un nivel alto, no es que no se vayan a desarrollar, solo es que nos tomara mucho tiempo de realizarla (o al menos eso estimamos).

# HU desarrollada

Se desarrollo la [Historia de Usuario 13](https://github.com/pizzo0/GRUPO10-2026-PROYINF/issues/13).

A pesar de no ser la Historia de Usuario más compleja de desarrollar, se decidio desarrollar esta ya que:

* Uno de los requisitos nuevos era especificamente hacer recomendaciones.
* Por temas de tiempo, era lo mas factible de hacer.
* Se consumio mucho tiempo rehaciendo el organizador de los formularios y arreglando otros problemas, por lo que principalmente dio tiempo a desarrollar esta Historia de Usuario.
* Comparada al resto de HUs, hay que hacer aun cambios en el sistema para poder implementarlas.
  * Por ejemplo, la de seleccionar modalidad, aun no la desarrollamos ya que hay que avanzar mas en el proceso de hacer la solicitud.

Basicamente, de lo minimo producto viable (MVP) que queremos lograr, esta era una de las cosas que si o si debiamos avanzar, ya que queremos como minimo cumplir con la mayor parte de puntos que requeria el cliente. El tiempo nos jugo en contra en este hito, por lo que con lo que ya teniamos, era lo mejor para avanzar ya.

## Lo implementado

Lo que se desarrollo fue:

* En el backend, la parte de la API que se encarga de procesar simulaciones y devolver los resultados, ahora tambien devuelve recomendaciones de otros posibles creditos.
* En el frontend, se hizo que se mostraran todas las opciones de creditos (la creada por el usuario y las recomendaciones), ademas de poder seleccionar la que mas le conviene al usuario.
* La logica de como se obtienen las recomendaciones, es que se toma el menor CAE, menor CTC y menor cuota mensual, de varias simulaciones que se hacen. Estas simulaciones, se hacen usando varios plazos y montos, usando los dados por el usuario como base.
  * Se toma el monto base, y se hace una variacion del 7.5% para arriba y para abajo, y se toman valores redondeados de esta variacion.
  * Se toma el plazo base, y se hace una variacion del 5% para arriba y para abajo, y se toman todos los plazos posibles de esta variacion.
  * Con todos estos valores, se hace la combinacion de todos los montos y plazos, y se toman los mejores, con los criterios mencionados anteriormente.
  * Si en algun caso, alguno se repite (por ejemplo, menor CAE y menor cuota mensual es el mismo monto y plazo), entonces se devuelven como 1 (en el mismo ejemplo, se menciona que es menor CAE y menor cuota).
  * Nos planteamos igual mejorarlo o añadir mas criterios para dar recomendaciones, pero por ahora es lo que logramos implementar.

Como esto ya esta implementado, se puede probar ya si se corre el sistema.

Aun falta desarrollar:

* Que estime la probabilidad de aprobacion.
* Que muestre esta estimación en pantalla.

Pero esto se desarrollara a la par de la [Historia de Usuario 14](https://github.com/pizzo0/GRUPO10-2026-PROYINF/issues/14), aun que su implementación no es compleja. Basicamente, lo que tendriamos que hacer seria utilizar el sistema de scoring de riesgo que ya tenemos, y hacer rangos de aprobacion estimadas para mostrarle al usuario.

## Tareas de la HU

Las tareas que implicaria hacer la HU 13, seria:

1. Implementar la logica de recomendación en el backend.
2. Modificar la API de simulación, para que pueda devolver las recomendaciones.
3. Modificar el Frontend para que muestre correctamente las opciones (su simulacion y las recomendaciones).
4. Permitir que el usuario pueda seleccionar correctamente alguna de las opciones.

## Qué más se desarrollo

En este hito, aparte de lo que se hizo para la HU seleccionada:
* Se ordeno bastante algunas partes del codigo.
* Se rehizo el organizador del multistep wizard form, como ya se menciono antes (que fue lo que mas tomo tiempo). En este mismo punto, ademas se le agrego:
  * El stepper (para mostrar en que paso va el usuario).
  * Se implemento que el formulario se guardara en la sesion, por lo que si el usuario recarga la pagina o se mueve de otra forma que no sea usando los botones de navegacion, no haya problemas de que se pierda la información.
  * El organizador ahora genera el formulario, por lo que de ahora en adelante sera mas facil mantener consistencia, ademas de hacer formularios mas rapido.
* Se modifico el diseño de la página, ademas de dejarlo mejor adaptado para pantallas pequeñas tambien (pero esto no tomo tanto tiempo).
* Se adapto todo (o lo más que se pudo) para utilizar todo los cambio que hicimos.
* Se adapto un poco mas el backend y frontend (el codigo nada mas, visualmente no cambio nada), de forma que podamos a futuro implementar los creditos hipotecarios o demas que se quiera implementar, pero por ahora esta hardcodeado que solo sean creditos de consumo.
* Se rompio el sistema de guardado de simulaciones :D (esto fue por implementar las recomendaciones, pero solo es problema con la estructura del objeto/json que se envia, lo cual es facil de solucionar).
* Y demas... que no son tan relevantes de mencionar (como modificaciones menores en componentes).