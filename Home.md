# Arduino Mega Wifi

![](images/arduino-small.jpg)

### Funcionamiento 🚀

Placa madre que incorpora un Arduino Mega 2560 + módulo WIFI ESP8266. Incluye un switch de conexión que permite la utilización de los modulos de la placa de forma conjunta o independiente. La incorporación de 62 Entradas/salidas digitales nos permite realizar proyectos que incorporen mayor cantidad de sensores.



### Características 📋

* **Dos CPU:** ATmega2560 (8 bits) y ESP8266 (32 bits)
* **Memoria Flash:** 8mb ESP8266
* **Velocidad del reloj:** 16MHz (ATmega2560) y 80MHz / 160MHz (ESP8266)
* **Voltaje de funcionamiento:** 5V (ATmega2560) y 3.3V (ESP8266)
* **Pines  E/S digitales:** 54 (ATmega2560) + 8 (ESP8266)
* **Pines de entrada analógica:** 16 (ATMEGA328P) + 1 (ESP8266)
* **Conexión:** Micro USB
* **Entrada de alimentación:**  7-12V

```
Proyectos para realizar:

- Estación metereológica, con envío de datos a un servidor.  
- Carro controlado mediante aplicación movil.
```

### A Trabajar ! 🔧

_Para introducirnos en el uso de esta placa realizaremos tres proyectos, uno para cada modulo de forma independiente y uno para el conjunto de integrado de ambos. Pero antes de comenzar debemos configurar el entorno de desarrollo._



### Composición de la placa 🤖

_Como mencionamos anteriormente la placa se compone de dos modulos que pueden ser utilizados mediante la activaciòn de los jumper ubicados en la placa tal como se muestra en la imagen._



_La variación en el estado del jumper definirà el estado de la placa,  en la siguiente tabla se especifica la configuracion  para cada uso:_


<table role="table">
<thead>
<tr>
<th align="left"></th>
<th align="center">1</th>
<th align="center">2</th>
<th align="center">3</th>
<th align="center">4</th>
<th align="center">5</th>
<th align="center">6</th>
<th align="center">7</th>
<th align="center">8</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><strong>ATmega2560&lt;-&gt;ESP8266</strong></td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">NoUSE</td>
</tr>
<tr>
<td align="left"><strong>USB &lt;-&gt;ATmega2560</strong></td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">NoUSE</td>
</tr>
<tr>
<td align="left">
<strong>USB&lt;-&gt;ESP8266</strong> <em>(upload sketch)</em>
</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">NoUSE</td>
</tr>
<tr>
<td align="left">
<strong>USB&lt;-&gt;ESP8266</strong> <em>(communication)</em>
</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">OFF</td>
<td align="center">NoUSE</td>
</tr>
<tr>
<td align="left"><strong>USB &lt;-&gt;ATmega2560&lt;-&gt;ESP8266</strong></td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">ON</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">NoUSE</td>
</tr>
<tr>
<td align="left"><strong>All independent</strong></td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">OFF</td>
<td align="center">NoUSE</td>
</tr>
</tbody>
</table>
