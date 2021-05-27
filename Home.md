## **Bienvenido a Atrapa 2 millones!!**
En este programa podrás disfrutar del concurso más emocionante de todos los tiempos.

El objetivo inicial del trabajo era recrear el famosísimo concurso televisivo de _Atrapa un millón_.
En este concurso la gente podrá poner a prueba sus conocimientos de cultura general sobre temas variados tales como deportes, historia o geografía.

El programa esta organizado de la siguiente manera:
* 2 estructuras:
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



