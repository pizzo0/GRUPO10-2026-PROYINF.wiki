# Cambios por Observaciones

A partir de las observaciones del Hito 2, se hicieron los siguientes cambios:
* Como la HU13 y la HU14 se solapaban, se reescribieron para que estas no dependan entre si. Siguen siendo practicamente lo mismo, pero la HU13 ya no depende de que se haga la HU14.
* La HU16, ahora es una mezcla entre lo que era la HU15 y la HU16, para que no fueran dependientes.
* La HU15, paso a ser sobre la captura automatica de datos a ser sobre el perfil financiero, ya que es relevante tanto para la simulacion, solicitud y la evaluacion de riesgo, para que sea mas detallada de lo que es ahora, y mas personalizada.
* La HU17, se descarto completamente ya que no consideramos que sea algo super relevante para el MVP, y se cambio por las notificaciones de credito, que consideramos que si es relevante para el MVP y toca post-its distintos a las otras historias de usuario (desembolso, cobranza y pago de cuotas).
* Se actualizaron las menciones a estas HUs en las secciones anteriores de la wiki. Por ejemplo, la mencion de la dependecia de la HU13 y HU14 en la estimacion y historia de usuario desarrollada en el hito 2.
* Se cambio el "imposible" a "Alto esfuerzo", ya que creemos que se alinea mas a lo que queriamos decir con "imposible". No era que realmente fuese imposible, solo era que tomaria demasiado tiempo de hacer, pero no que no fuese posible hacerse. Igualmente se entiende, y se actualizo tanto esto como la tabla de Story Points, considerando tambien los cambios de las HUs.

# Que más se desarollo

A parte de la HU desarrollada, se desarrollo lo siguiente:

* Se reworkeo el backend y la bdd, para dejar de lado el "spaninglish" y que a veces se utilizara camelCase y otras veces snake_case, dejando camelCase para todo (o todo lo que se pudo).
* Se mejoro el schema de la bdd, a una que fuese mas acorde a lo que queremos hacer, ya que el schema anterior era demasiado simple.
* Se ordeno el backend y se hizo en general un rework de como se manejaba la configuracion de los creditos.
* Se arreglaron varios componentes del backend por los cambios que se hicieron a la bdd, y en su gran parte ya esta todo funcional, solo detalles pequeños en el momento que estoy escribiendo esto no funcionan, como el guardar simulaciones (si funciona para cuando mandemos el hito, es porque se alcanzo a arreglar jaja).
* Se movio a `/shared/schemas/schema.js` lo que antes estaba en `/frontend/src/schemas/schema.js`, para aprovechar estos esquemas que se hicieron con zod, para validar lo mismo en en backend y en el frontend, sin tener que repetir codigo o tener que estar copiando lo del frontend al backend y viceversa.
* Se arreglo en el frontend tambien algunos formularios y ya se dejo bastante estable el orquestador de los formularios (el wizard multistep form).
* Se modifico el navbar, para que fuese mas bonito realmente no es que hubiese realmente un problema con el.
  * Algunos botones en el navbar no hacen nada o muestran la pagina de placeholder, pero es porque se planean desarrollar luego!! (o se descartaran luego jaja).
* Se hizo un config en el frontend, con los paths, fields, options y texts, para dejar mas a mano ciertas cosas que luego quizas se quieran modificiar, y que sea mas facil hacerlo. Por ejemplo, si se quiere cambiar la validacion de un field que se ocupa en muchas partes, que con cambiarlo ahi ya se cambie en todas partes, o tambien que en todas partes los textos de ayuda de un input que se utliza en varias partes, sean iguales, etc.
* Y demas... que no me acuerdo porque fue mucho, o porque no son tan importantes (como cambios pequeños en ciertos componentes o similar).