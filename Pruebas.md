
Pruebas

Caso 1: Equipo con comportamiento normal

Datos de entrada:
Datos originales utilizados en la ejecución del programa.

Resultado esperado:
El equipo debe clasificarse como Normal porque no supera el umbral X = 3.

Resultado obtenido:
Equipo 0: 0 intentos fallidos - Normal.

Observaciones:
No fue necesario realizar modificaciones. El resultado obtenido coincide con el resultado esperado.

Caso 2: Equipo que supera el umbral

Datos de entrada:
Datos originales utilizados en la ejecución del programa.

Resultado esperado:
El equipo debe clasificarse como Sospechoso porque supera el umbral X = 3.

Resultado obtenido:
Equipo 1: 7 intentos fallidos - Sospechoso.

Observaciones:
No fue necesario realizar modificaciones. El resultado obtenido coincide con el resultado esperado.

Caso 3: Caso límite

Datos de entrada:
Se modificaron temporalmente los datos de entrada para que el Equipo 0 tuviera exactamente 3 intentos fallidos.

Resultado esperado:
El equipo debe clasificarse como Normal, ya que la condición utilizada es "> 3".

Resultado obtenido:
Equipo 0: 3 intentos fallidos - Normal.

Observaciones:
Se modificaron temporalmente los datos de entrada para generar exactamente X = 3 intentos fallidos. No fue necesario modificar la lógica del programa.