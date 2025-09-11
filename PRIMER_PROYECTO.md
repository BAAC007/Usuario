## USUARIO

#Introducción breve y contextualización
El proyecto que les enseñare a continuación, voy a demostrar el uso de elementos de programas informáticos, Antes de detallar en un programa de una complejidad mayor, voy a demostrar la utilidad de los elementos constructivos que he usado para crear este programa.

#Desarrollo detallado y preciso
Para la creacion de este programa, debemos usar recursos como lo son: Docstrings, Variables, Comandos, Funciones, declaraciones condicionales, palabras claves, constantes, metodos y salidas por consola y mediante ventanas emergentes.

#Para crear un programa intentamos que tenga los siguientes bloques:

*


```tml
<script>

    var nombreReal = "Bryan"; //variable definida n1
    var nombreFalso = window.prompt("Digite su Usuario");//variable definida n2
    

function usuario(){

    if (nombreReal == nombreFalso)
    
    {//Identificar si el usuario es el verdadero
        console.log("En efecto, usted es", nombreReal);
    }
    
    else
    {
        console.log("Usuario Equivocado");
        function repiteUsuario(){
            //console.log("Usuario equivocado"); //en la siguiente linea use window.prompt para generar una ventana para comprobar si es verdadero el usuario
        
            let nombre = window.prompt("Escriba correctamente su Usuario por favor") ;//en la siguiente linea es para verificar que el usuario sea el correcto
        
            if (nombreReal == nombre)
            {
                console.log("Bienvenido",nombreReal);
            }
            else
            {
                console.log("Usuario Equivocado");
                console.log("espere 25 segundos porfavor");
                const end = Date.now() + 25*1000;
            
                function mostrarTiempoTranscurrido()//el papel de esta funcion es ser un temporizador para volver a ingresar en este caso el usuario
                {
                    const tiempoTranscurrido = Math.floor((end - Date.now())/ 1000);
                    if (tiempoTranscurrido > 0)
                    {
                        console.log("Ha trancurrido ", tiempoTranscurrido, "segundos");

                        setTimeout(mostrarTiempoTranscurrido, 100);
                    }
                }
                //en las siguientes tres lineas se usan para saber en que momento emergeran la alerta y la ventana para volver a ingresar el usuario
                setTimeout(mostrarTiempoTranscurrido, 100);
                setTimeout(() => alert("Puede intentar nuevamente acceder al Usuario"), 24000);
                setTimeout(()=> window.prompt(repiteUsuario()), 25000);
                
                
            }
        }
        repiteUsuario();
        
    
    }
    
}

usuario();

</script>
```

#COMENTARIO

La verdad este ha sido mi primer codigo, es algo basico pero de aquí puedo decir que empecé a hacer codigo por mi propia cuenta.
