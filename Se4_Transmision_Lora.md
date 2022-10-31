# Transmisión LoRa 1
La siguiente información está basada en el libro de Sergio Méndez: "Edge Computing Systems with Kubernetes", https://learning.oreilly.com/library/view/edge-computing-systems/9781800568594/B16945_12_Final_PG.xhtml#_idParaDest-229.

El protocolo de transmisión inalámbrica **LoRa (Long Range)** se puede usar para recibir y enviar datos a través de largas distancias usando dispositivos de baja potencia, **cuya batería puede durar hasta 10 años**. Se pueden usar _dispositivos de frontera (edge devides)_ con páneles solares y otras fuentes de energía.

Para desarrollar los ejercicios del libro los requerimientos técnicos que se necesitan son:
 
1. 2 ESP32 microcontrollers con el módulo LoRa instalado, se usa el modelo **Heltec ESP32 + Lora v2**; uno para enviar y el otro para recibir.
2. Un cluster mono modo o multi nodo K3, que puede usar dispositivos ARM con _MetalLB_ y _Longhorn_ instalados. Este ejemplo es probado usando Raspberry Pi 4B con 4 GB de RAM y usando Ubuntu 20.04 o superior para ARM de 64 bits.
3. Un cluster Kubertnete alojado en un proveedor público como AWS, Azure, Google, o en su nube privada.
4. Un sensor DHT11 Keyes para leer datos de temperatura y humedad.

## Protocolo LoRa inalámbrico y computación de frontera
La _LoRaWAN_ es una arquitectura de red que usa una topología de _estrella de estrellas_, en la cual la puerta de enlace transmite mensajes entre _dispositivos de frontera_. En América se usa la frecuencia de transmisión de 915,433 MHz, mientras que en Europa se usa la frecuencia de 868.  



    