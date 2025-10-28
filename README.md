# Proyecto: Display LCD con Configuración Manual en Proteus

## Descripción general
Este proyecto muestra la simulación de un **display LCD configurado manualmente** en **Proteus**, sin el uso de microcontroladores ni programación. Todo el control se realiza directamente por medio de **interruptores DIP** y conexiones lógicas que permiten enviar comandos y datos de forma manual al LCD.  
El objetivo es comprender a detalle el funcionamiento interno del módulo LCD y cómo responde a las señales de control y datos cuando se manipulan directamente.

## Funcionamiento
El circuito utiliza un **display LCD modelo LM016L (16x2)** conectado a una serie de interruptores que simulan las líneas de control y datos del módulo.  
- Los pines **RS**, **RW** y **E** se controlan mediante interruptores individuales.  
- Las líneas **D0 a D7** se manejan con bancos de interruptores que representan los bits de cada instrucción o carácter.  
- El pin **VEE** se conecta a un potenciómetro para ajustar el contraste del display.  

Mediante la activación manual de las combinaciones adecuadas de los interruptores, el usuario puede enviar **comandos de configuración**, **instrucciones de movimiento del cursor** o **caracteres ASCII** para que se muestren en pantalla.  
Este método permite observar cómo se inicializa, configura y actualiza el LCD paso a paso, entendiendo la secuencia de control sin depender de un programa cargado en un microcontrolador.

## Componentes principales
- **Display LCD LM016L (16x2)**  
- **DIP Switches (DSW1, DSW3, etc.)** para el control de datos y comandos.  
- **Resistencias** para limitar corriente en las líneas de control.  
- **Potenciómetro** para el ajuste de contraste.  
- **Fuente de alimentación DC** para alimentar el circuito.  

## Objetivo del proyecto
El propósito de este proyecto es **demostrar el funcionamiento del LCD a nivel de hardware**, controlando cada señal de manera manual para comprender el proceso de inicialización, envío de comandos y visualización de datos.  
De esta forma, el estudiante adquiere una comprensión más profunda sobre cómo opera el módulo LCD internamente, sin depender de microcontroladores ni código.

## Requisitos
- **Software:** Proteus 8 o superior.  
- **Componentes:** LCD LM016L, DIP switches, resistencias, potenciómetro, y fuente de alimentación.  

## Uso
1. Abrir el proyecto en Proteus.  
2. Ajustar el potenciómetro para definir el contraste del LCD.  
3. Activar los interruptores correspondientes a los bits del comando o carácter deseado.  
4. Manipular las señales RS, RW y E para enviar la instrucción al LCD.  
5. Observar la respuesta del display y el resultado de la operación manual.