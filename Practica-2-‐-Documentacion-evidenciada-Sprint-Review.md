Práctica 2: Manager de un grupo musical (K-pop)

Documentación evidenciada — Sprint 1

Historias de usuario

HU-00 a HU-08.

Objetivo del Sprint

Tener una Idol funcional que se manipula por apuntador: crearla, mostrarla, hacerla ensayar y descansar
y saber si sigue activa.

Criterios de aceptación del Sprint Review

El Sprint se acepta cuando se comprueba que:

- Las tres formas de leer "fans" imprimen el mismo valor y las dos direcciones "%p" coinciden.
- "mostrar(&jennie)" imprime todos los datos de la Idol.
- Veinte llamadas a "descansar" nunca superan "energia_max" y veinte llamadas a "ensayar" nunca reducen la energía por debajo de 0.
- La estudiante explica qué se copia al pasar un "struct" por valor y qué se copia al pasar un apuntador.

Evidencias del trabajo realizado
- Lectura de "fans",direcciones y función "mostrar"
<img width="260" height="194" alt="Captura de pantalla de 2026-10-31 23-17-54" src="https://github.com/user-attachments/assets/53578951-5204-4402-aadf-299349f023f2" />

- Pruebas de "ensayar" y "descansar": 
<img width="145" height="248" alt="Captura de pantalla de 2026-10-31 23-19-03" src="https://github.com/user-attachments/assets/24e8a28b-1047-41ed-99f0-c12f07ed5cf6" />


HU-08: Paso por valor y paso por apuntador

La actividad de HU-08 no se realizó durante el desarrollo. Para la explicación del Sprint Review, se considera lo siguiente:

- Paso por valor: la función recibe una copia del "struct"; modificar esa copia no cambia la variable original.
- Paso por apuntador: la función recibe la dirección del "struct" y puede acceder o modificar la variable original mediante el apuntador.


---

Documentación evidenciada — Sprint 2

Historias de usuario

HU-09 a HU-14.

Objetivo del Sprint

Proteger las funciones contra "NULL" y apuntadores repetidos, intercambiar apuntadores y empezar a conectar estructuras creando "Cancion" y asignándola a una "Idol".

Criterios de aceptación del Sprint Review
El Sprint se acepta cuando se comprueba que:
- "colaboracion(&jennie, &jennie)" devuelve 0 sin cambiar nada y "colaboracion(NULL, &rose)" no detiene el programa.
- La dinámica de turnos termina y anuncia quién conserva energía.
- La estudiante explica la diferencia entre intercambiar estructuras e intercambiar apuntadores.
- Una misma canción puede asignarse a dos integrantes y "asignar_cancion(&jennie, NULL)" permite quitarla.


Evidencias del trabajo realizado
- Prueba de dinámica por turnos:
<img width="161" height="67" alt="Captura de pantalla de 2026-10-31 23-37-29" src="https://github.com/user-attachments/assets/84ba817c-62ed-40a9-8989-a187e38e7249" />
 
- Colaboración entre dos idols:
<img width="305" height="98" alt="Captura de pantalla de 2026-10-31 23-48-27" src="https://github.com/user-attachments/assets/a6f64e0e-7166-4515-a9fb-ead0636c3f08" />

- Asignación y eliminación de canciones: 
<img width="286" height="75" alt="Captura de pantalla de 2026-10-31 23-49-47" src="https://github.com/user-attachments/assets/bdced986-9a93-4774-ae87-85dac076b848" />


HU-11: Intercambio de estructuras e intercambio de apuntadores

Para la explicación del Sprint Review se considera lo siguiente:

- Intercambiar estructuras: se intercambia el contenido de las variables, es decir, sus campos.
- Intercambiar apuntadores: se intercambian las direcciones almacenadas en los apuntadores; las estructuras originales permanecen en sus lugares.


---

Documentación evidenciada — Sprint 3

Historias de usuario

HU-15 a HU-20.

Objetivo del Sprint

Completar la relación entre "Idol", "Cancion" y "Grupo" (popularidad con bono y líder) y recorrer el arreglo de integrantes con aritmética de apuntadores.

Criterios de aceptación del Sprint Review

El Sprint se acepta cuando se comprueba que:

- "popularidad_total" funciona con una Idol sin canción y, si "discos[0].vigencia = 0", la canción deja de dar bono a todas las integrantes que la comparten.
- "cambiar_lider" devuelve 0 con "NULL", con una Idol fuera del grupo y con un lugar del arreglo que todavía no es integrante.
- "mostrar_grupo" recorre con apuntador, sin utilizar "[]", y sigue funcionando al invertir el recorrido.
- "idol_mas_cansada(NULL)" devuelve "NULL" y "descansar" cambia a la integrante original dentro del grupo.

Evidencias del trabajo realizado:
- Definición e inicialización del grupo: 
<img width="143" height="58" alt="Captura de pantalla de 2026-11-01 00-05-56" src="https://github.com/user-attachments/assets/2ec8b773-a5cd-4a06-9bf2-543d278ecccc" />

- Pruebas para cambiar a la líder: 
<img width="228" height="107" alt="Captura de pantalla de 2026-11-01 00-55-55" src="https://github.com/user-attachments/assets/7372a400-62cd-4950-907f-7a526f9b9a0e" />

- Recorrido del grupo con apuntadores:
<img width="174" height="160" alt="Captura de pantalla de 2026-11-01 00-58-03" src="https://github.com/user-attachments/assets/acaf9024-6481-4699-a55a-5d50bdb08b64" />

- Conteo de integrantes activas y búsqueda de la más cansada:
<img width="274" height="160" alt="Captura de pantalla de 2026-11-01 00-59-55" src="https://github.com/user-attachments/assets/d4fe2859-ef0d-4d22-bef1-9b800f4fd759" />


---

Documentación evidenciada — Sprint 4

Historias de usuario

HU-21 a HU-25.

Objetivo del Sprint

Dar conciertos que gasten energía y canciones, preparar la presentación del grupo y defender las decisiones de diseño del programa.

Criterios de aceptación del Sprint Review

El Sprint se acepta cuando se comprueba que:

- Tras varios conciertos, la vigencia de la canción compartida baja y, al llegar a 0, deja de dar bono.
- "preparar_presentacion", llamada varias veces, nunca deja energías fuera del rango de 0 a "energia_max".
- El programa no falla si el grupo no tiene líder o si la líder no tiene canción.
- Cada integrante explica por qué una función recibe apuntador y por qué lleva o no "const".


HU-22: Equivalencia entre arreglos y apuntadores

Para la explicación del Sprint Review se considera que el nombre de un arreglo representa la dirección de su primer elemento. Por eso, expresiones como "miembros[i]" y "*(miembros + i)" permiten acceder al mismo elemento.

HU-25: Justificación del diseño de las funciones

La tabla de funciones debe indicar:

- El tipo de parámetro: valor, apuntador o apuntador constante.
- Si la función modifica o solamente consulta los datos.
- La razón por la que recibe ese tipo de parámetro y utiliza o no "const".

Evidencias del trabajo realizado:
- Pruebas de conciertos y vigencia de canciones:

<img width="363" height="326" alt="Captura de pantalla de 2026-11-01 01-08-37" src="https://github.com/user-attachments/assets/4b9e5ce9-407a-40a3-b090-d3c3a3daa891" />

- Equivalencia entre arreglos y apuntadores: 

<img width="248" height="88" alt="Captura de pantalla de 2026-11-01 01-09-09" src="https://github.com/user-attachments/assets/d586d424-2a9d-4ca7-a8ca-545dafc909c5" /> 

- Tabla de justificación de las funciones: 
<img width="656" height="554" alt="Captura de Pantalla 2026-10-31 a la(s) 21 12 31" src="https://github.com/user-attachments/assets/8bec5d47-90ff-4e81-9104-91673e19060c" />


