# USUARIO
-Resumen
Este es mi primer código y es solo ingresar su usuario. En este caso use mi nombre como usuario al ingresar incorrectamente el usuario 2 veces se activara una cuenta regresiva de 25 segundos para volver a intentar ingresar el usuario.

-Explicacion del codigo
El código genera una ventana emergente que pide ingresar el usuario. En este caso "Bryan", si ha ingresado correctamente el usuario se imprimirá un mensaje que dirá "En efecto, usted es Bryan", en el caso contrario el código le dirá "Usuario Equivocado", después de mostrar este mensaje tendrá otra oportunidad de ingresar correctamente el usuario y en el caso de volver a ingresar incorrectamente el usuario se va a imprimir un mensaje que dirá "Usuario Equivocado" y le seguirá una cuenta regresiva de 25 segundo y al finalizar dicha cuenta regresiva se le dará oportunidad nuevamente de ingresar el usuario.

```tml
<script>

    var nombreReal = "Bryan"; //variable definida n1
    var nombreFalso = window.prompt("Digite su Usuario");//variable definida n2
    //console.log(nombre);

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
