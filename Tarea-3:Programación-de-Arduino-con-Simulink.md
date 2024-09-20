## Programación de Arduino Mega 2560 con Simulink

Es una versión mejorada de compañeros de gama con mejoras de almacenamiento y procesamiento, ideal para la realización de proyectos más grandes como en nuestro caso el **control de robots**.

El microprocesador que implementa está fabricado con tecnología CMOS, y está optimizado en consumo energético respecto la velocidad de procesamiento.

Para su programación debe de ser enchufado con un USB al ordenador. 

Para que sea posible la programación de la placa desde simulink, según el soporte de MATLAB es necesario instalar el siguiente paquete dedicado a este fin: ** “MATLAB Support Package for Arduino”**. Esto nos dará, aparte de facilidades para la implementación, un conjunto de bloques que nos serán bastante útiles para ello.

Una vez tenemos el programa, para su implementación en la placa debemos hacer los siguiente: dentro de Simulink procedemos a abrir la pestaña **Modeling/Model Settings** y en la opción **Hardware implementation** tendremos un desplegable de Hardware board, donde podremos encontrar nuestro modelo de Arduino y así poder implementar nuestro programa.
