# Bienvenido a Cómete el Rosco 

![](https://github.com/aigora/twQ103_1920-twq103-comete-el-rosco/blob/master/caps%20pantalla/t%C3%ADtulo.jpg?raw=true)
Aquí explicaremos como funciona nuestro juego. 
Consiste en una serie de 26 preguntas cada una de ellas correspondiente a una letra del abecedario. Con este juego podrás poner en práctica tus conocimientos básicos. 

### Logo

![](https://github.com/aigora/twQ103_1920-twq103-comete-el-rosco/blob/master/logo.png?raw=true)

## Diagrama de flujo 
Nuestro juego funciona de la siguiente manera:

![](https://github.com/aigora/twQ103_1920-twq103-comete-el-rosco/blob/master/c%C3%B3mete-el-rosco.png?raw=true)

## Menú
Como hemos visto en el diagrama , el juego comienza con un menú que consta de 3 opciones: 
1. Iniciar sesión (1)
2. Registrarse (2)
3. Salir del juego (3) 

Esta parte del código se encuentra en la función `Menu();` donde hemos puesto un bucle `do{}while()` para que cuando se escriba una opción incorrecta se vuelva a generar la pregunta:

`int Menu() {
	int opcion1;
	do{
		printf("  ELIGE UNA OPCION:\n");
		printf("  ----------------\n");
		printf("     INICIO SESION    ('1')\n");
		printf("     REGISTRARSE      ('2')\n");
		printf("     SALIR            ('3')\n");
		scanf("%d", &opcion1);	
	}while(opcion1 != 1&&opcion1 != 2&&opcion1 != 3);
	return opcion1;	
}`

Hemos decidido utilizar el condicional `switch (opcionMenu) {` para llevar a cabo las tres funcionalidades requeridas (case1: inicio de sesión/ case2: registrarse/ case3: salir del juego).

![](https://github.com/aigora/twQ103_1920-twq103-comete-el-rosco/blob/master/menu.jpg?raw=true)

###  Inicio de sesión 
En esta opción el jugador podrá entrar al juego con un usuario ya registrado , el cual habrá sido guardado en el fichero. 
Se le pedirá el nombre de usuario y la contraseña, de tal manera que si alguno de los dos términos son incorrectos se le notificara en pantalla. En el caso de que los haya introducido correctamente podrá continuar con el juego.

`case 1: 
			printf("        INICIAR SESION:\n");
			printf("   Usuario: \n");
			scanf("%s", inicioUsuario.nombre);
			printf("   Contrasena: \n");
			scanf("%s", inicioUsuario.contrasena);
			printf("\n");
			`

![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/menu.jpg)

###   Registro 
En esta opción el jugador podrá crear un nuevo usuario y una nueva contraseña que debe estar compuesta por letras, estos datos serán guardados en el fichero para su posterior uso. 

`case 2:
			printf("        REGISTRARSE:\n");
			printf("   Nuevo Usuario: \n");
			scanf("%s", usuarioNuevo.nombre);
			printf("   Nueva Contrasena: \n");
			scanf("%s", usuarioNuevo.contrasena);`


![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/registro.jpg)
###  Salir del Juego
Si el jugador selecciona esta opción el juego terminará de inmediato. 

`case 3:
			return 0;
}`

## Instrucciones 
Para pasar de pregunta se debe introducir "pasa". Las respuestas deben escribirse siempre en minúscula. Y en el caso de que la palabra contenga tildes, estas se omitirán.

![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/intrucciones.jpg)

## Preguntas 
Una vez leídas las instrucciones comienza el juego. irán apareciendo diferentes preguntas en orden alfabético y el jugador deberá responderlas. 
Por cada pregunta respondida correctamente se sumará un punto a la puntuación final. Las preguntas respondidas incorrectamente o pasadas no se contabilizarán.
El código necesario para llevar a cabo esta estructura, lo hemos decidido poner dentro de la funcion `int Preguntas();` para dejar la funcion `int main() {` más limpia y ordenada. Podemos observar dentro del código de la función un condicional con un `strcmp(resultadoA, respuesta)==0` para analizar si la respuesta es la buscada. En este punto al responder correctamente a la pregunta la puntuación crecerá `printf("        Respuesta Correcta\n");
	puntuacion++;`

`printf("        -CON LA 'A': \n");
printf("   Planta de tronco lenoso, grueso y elevado que se ramifica a cierta altura del suelo formando la copa.\n");
scanf("%s", respuesta);
if(strcmp(resultadoA, respuesta)==0) {
	printf("        Respuesta Correcta\n");
	puntuacion++;
}else if(strcmp(respuesta, pasa)==0){
	printf("        Vas a la siguiente pregunta\n");
}else{
    printf("        Respuesta incorrecta\n");
}`

### Respuesta correcta
![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/respuesta%20correcta.jpg)
### Respuesta incorrecta
![](https://github.com/aigora/twQ103_1920-twq103-comete-el-rosco/blob/master/respuesta%20incorrecta.jpg?raw=true)
### Pasar pegunta
![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/pasa.jpg)
## Final
Al terminar de contestar todas las preguntas se sumará la puntuación total del jugador y saldrá por pantalla. Además aparecerá la puntuación máxima hasta el momento. 
Para encontrar la puntuación más alta de las que tenemos guardadas en el fichero hemos utilizado un bucle `for (j=1; j<contador; j++) {` de esta forma el concursante podrá saber si ha superado al resto de contrincantes o no.

` max=vectorUsuario[j].puntuacion;
	 for (j=1; j<contador; j++) {
	 	if(vectorUsuario[j].puntuacion>max){
	 		max=vectorUsuario[j].puntuacion;
		 }
	 }`

![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/final.jpg)
## Fichero
Por último el programa imprimirá todos los datos que se han introducido (usuario, contraseña, puntuación) en un fichero que llamará: usuarios.txt.
Para llevar a cabo este código hemos creado la función: 

`void Cfichero(struct Tusuario vectorUsuario[], struct Tusuario usuarioNuevo, int contador, int puntuacion);
`

![](https://raw.githubusercontent.com/aigora/twQ103_1920-twq103-comete-el-rosco/master/caps%20pantalla/fichero.jpg)
