Para conectarnos a nuestro modulo HM-10 vamos a emplear un FTDI USB-TTL de forma que podamos lanzar una consola serie y probar los comandos. 

En este caso, nuestro HM-10 (chino) funciona a 5v, y para comunicarse debemos configurar la conexion con nueva linea y retorno de carro, 9800 8N1 y NL & CR activados.

Como ejemplo podemos emplear el monitor serie de Arduino IDE.

Un crack todo explicado super clarito.
http://www.martyncurrey.com/hm-10-bluetooth-4ble-modules/

Un tal Jose explica algo sobre como conectar.
https://forum.banggood.com/forum-topic-57695.html

>   AT
OK
> AT+HELP
********************************************************************
* Command             Description			           *
* ---------------------------------------------------------------- *
* AT                  Check if the command terminal work normally  *
* AT+RESET            Software reboot				   *
* AT+VERSION          Get firmware, bluetooth, HCI and LMP version *
* AT+HELP             List all the commands		           *
* AT+NAME             Get/Set local device name                    *
* AT+PIN              Get/Set pin code for pairing                 *
* AT+PASS             Get/Set pin code for pairing                 *
* AT+BAUD             Get/Set baud rate		                   *
* AT+LADDR            Get local bluetooth address		   *
* AT+ADDR             Get local bluetooth address		   *
* AT+DEFAULT          Restore factory default			   *
* AT+RENEW            Restore factory default			   *
* AT+STATE            Get current state				   *
* AT+PWRM             Get/Set power on mode(low power) 		   *
* AT+POWE             Get/Set RF transmit power 		   *
* AT+SLEEP            Sleep mode 		                   *
* AT+ROLE             Get/Set current role.	                   *
* AT+PARI             Get/Set UART parity bit.                     *
* AT+STOP             Get/Set UART stop bit.                       *
* AT+START            System start working.			   *
* AT+IMME             System wait for command when power on.	   *
* AT+IBEA             Switch iBeacon mode.	                   *
* AT+IBE0             Set iBeacon UUID 0.            	           *
* AT+IBE1             Set iBeacon UUID 1.            	           *
* AT+IBE2             Set iBeacon UUID 2.            	           *
* AT+IBE3             Set iBeacon UUID 3.            	           *
* AT+MARJ             Set iBeacon MARJ .            	           *
* AT+MINO             Set iBeacon MINO .            	           *
* AT+MEA              Set iBeacon MEA .            	           *
* AT+NOTI             Notify connection event .                    *
* AT+UUID             Get/Set system SERVER_UUID .            	   *
* AT+CHAR             Get/Set system CHAR_UUID .            	   *
* -----------------------------------------------------------------*
* Note: (M) = The command support slave mode only. 		   *
* For more information, please visit http://www.bolutek.com        *
* Copyright@2013 www.bolutek.com. All rights reserved.		   *
*******************************************************************

> AT+ROLE1 // set up as Master

> AT+INQ // look for nearby Slave

> AT+CONN1 // connect to SLAVE 1.

## Services  & Characteristics
El HM10 dispone de un conjunto de caracteristicas predefinidas y una modificable.

Si abrimos el custom service y pulsamos sobre w, podemos enviar cosas al arduino.


## Led de estado
 There is no need to upload the code to test the AT commands. It just should work if you realize the basic connections and open the serial monitor with 9600 bauds and NL & CR. Of course, send "AT" without quotes.


For the LED status, blinking is normal (no sleep):

- The LED is blinking then your module is waiting for connection.

- The LED is ON then the module is connected.

- The LED is OFF then the module is sleep.


By default, the module don't enter into sleep mode until you send "AT+SLEEP" (There won't be your problem).

Sleep mode just make sense if you are a Slave module and you are connected with a master and want to save power, then you put to sleep the module and wake it up when you need to transmit some data.


When I said "short low level pulse" i mean a basically button operation (pull-up resistor): you have a HIGH level in the pin (button not pressed), turn it to LOW level (button pressed) and then go back to a high level (button released). You can also simulate this with a microcontroller pin: 