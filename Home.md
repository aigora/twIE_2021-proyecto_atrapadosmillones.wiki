# **Bienvenido a Atrapa 2 millones!!**
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/logo.png)

En este programa podrás disfrutar del concurso más emocionante de todos los tiempos.

El objetivo inicial del trabajo era recrear el famosísimo concurso televisivo de _Atrapa un millón_.
En este concurso la gente podrá poner a prueba sus conocimientos de cultura general sobre temas variados tales como deportes, historia o geografía.

El programa esta organizado de la siguiente manera:

### 2 estructuras:
 >Una para identificar al participante
```
typedef struct
{
    char nombre[50];
    char usuario[50];
    int edad;

}jugador;

```
>Otra para hacer un resumen de lo que ha ganado y perdido
```
typedef struct
{
    int perdidas[6];
    int fin;
}premio;
```
### 4 funciones:
>Una función para calcular el dinero que le queda después de la pregunta
```
int drestante(int d,int r)
{
    int dres;
    dres = d-(r*1000);
    return dres;
}
```
>Una función que calcula el dinero que ha perdido en la pregunta
```
int resta(int election[5],int correcta)
{
    int r;
    r = election[0]+election[1]+election[2]+election[3]+election[4]-correcta;
    return r;

}
```
>Una función para cada una de las preguntas, este caso concreto es el de la primera pregunta, el resto son similares pero variando el fichero, y el nombre de la función.
```
void pregunta11()
{
    FILE *p1;
    int p11=0;
    char pregunta1[500];
    p1=fopen("pregunta11.txt","r");
    fscanf(p1,"%[^'.']",pregunta1);
    fclose(p1);
    while(pregunta1[p11]!='\0')
    {
        printf("%c",pregunta1[p11]);
        p11++;
    }
}
```
>Una función para cada una de las respuestas, este es el caso concreto de la respuesta a la primera pregunta, pero el resto de preguntas siguen el mismo patrón que esta, solo que cambiando el fichero y el nombre de la función.
```
 void respuesta11()//funcion para la respuesta a la pregunta
 {
    FILE *r1;
    int r11=0;
    char respuesta1[700];
    r1=fopen("respuesta11.txt","r");
    fscanf(r1,"%[^'!']",respuesta1);
    fclose(r1);
    while(respuesta1[r11]!='\0')
    {
        printf("%c",respuesta1[r11]);
        r11++;
    }  
}
```
### Ejecución del programa
>Al ejecutar el programa, lo primero que tendrá que hacer el usuario es introducir su nombre, edad y nombre con el que quiere ser nombrado, esto se realiza mediante el uso de la estructura _jugador_. Una vez haya hecho eso, verá el menú del programa como aparece en la imagen: 
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/inicio_programa.PNG)

>Al introducir 1, seleccionas explicación y juegos:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/explicacion_y_reglas.png)

>Al introducir 2, seleccionas el dinero con el que quieres jugar y con ello el nivel de dificultad del juego:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/condiciones_iniciales.png)

>Al introducir 3, aparece una serie de juegos similares que podrían gustar al usuario:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/otros_juegos.png)

>Al introducir 4, directamente comienza el juego. Y te da a elegir entre 2 cantidades distintas de dinero con el que quieres jugar. Siendo la opción con menos dinero la que contiene preguntas con nivel de dificultad fácil o relativamente fácil, mientras que la opción 2, de más dinero, contiene preguntas de nivel difícil:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/juego.png)

>Si seleccionas la opción 1 con 50k, comienza con la primera pregunta de nivel fácil con algunas indicaciones acerca de como responder a la pregunta:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/opcion1.png)

>Si por el contrario seleccionas la opción 2 con 100k, comienza con la primera pregunta de nivel difícil, con indicaciones acerca de cómo responderla:
![](https://github.com/aigora/twIE_2021-proyecto_atrapadosmillones/blob/master/im%C3%A1genes/opcion2.png)

## Ficheros