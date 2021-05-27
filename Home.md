## **Bienvenido a Atrapa 2 millones!!**
En este programa podrás disfrutar del concurso más emocionante de todos los tiempos.

El objetivo inicial del trabajo era recrear el famosísimo concurso televisivo de _Atrapa un millón_.
En este concurso la gente podrá poner a prueba sus conocimientos de cultura general sobre temas variados tales como deportes, historia o geografía.

El programa esta organizado de la siguiente manera:
* 2 estructuras:
```
typedef struct //estructura para  identificar a la persona que usa el programa
{
    char nombre[50];
    char usuario[50];
    int edad;

}jugador;

```
```
typedef struct //estructura que se usa al final para hacer un resumen de la jugada diciendo el dinero que ha perdido en cada pregunta y el dinero ganado
{
    int perdidas[6];
    int fin;
}premio;
```



