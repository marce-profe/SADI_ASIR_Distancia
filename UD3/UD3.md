# Unidad 3 - Seguridad lógica. Criptografía.

## Índice

1. [Introducción](#1-introducción) — 3
   - [Criptografía](#11-criptografía) — 3
   - [Elementos de un sistema criptográfico](#12-elementos-de-un-sistema-criptográfico) — 3
   - [Fortaleza de un algoritmo de cifrado](#13-fortaleza-de-un-algoritmo-de-cifrado) — 4
   - [Un poco de historia](#14-un-poco-de-historia) — 4
   - [Clasificación de los algoritmos de cifrado](#15-clasificación-de-los-algoritmos-de-cifrado) — 8
2. [Criptografía de clave simétrica](#2-criptografía-de-clave-simétrica) — 8
   - [Cifrado por bloques](#21-cifrado-por-bloques) — 10
     - [DES](#211-des-data-encryption-standard) — 10
     - [AES](#212-aes-advanced-encryption-standard) — 11
   - [Cifrado de flujo](#22-cifrado-de-flujo) — 11
     - [WEP](#221-wep-wired-equivalent-privacy) — 11
3. [Criptografía de clave asimétrica](#3-criptografía-de-clave-asimétrica) — 11
   - [RSA](#31-rsa-rivest-shamir-y-adleman) — 13
   - [DSA](#32-dsa-digital-signature-algorithm) — 13
   - [ElGamal](#33-elgamal) — 13
4. [Criptografía híbrida](#4-criptografía-híbrida) — 13
5. [Criptografía cuántica](#5-criptografía-cuántica) — 14
6. [Funciones resumen (hash)](#6-funciones-resumen-hash) — 15
   - [Características](#61-características) — 15
   - [Características de una función hash robusta](#62-características-de-una-función-hash-robusta) — 16
   - [Principales usos](#63-principales-usos-de-las-funciones-hash) — 16
   - [Firmas digitales](#64-firmas-digitales) — 16
   - [Algoritmos hash](#65-algoritmos-hash) — 17
     - [MD5](#651-md5-message-digest-algorithm-5) — 17
     - [SHA](#652-sha-secure-hash-algorithm) — 17
7. [Gestión de claves públicas](#7-gestión-de-claves-públicas) — 17
   - [Redes o anillos de confianza](#71-redes-o-anillos-de-confianza) — 17
   - [Infraestructura de clave pública (PKI)](#72-infraestructura-de-clave-pública-pki) — 18
     - [Certificado digital](#721-certificado-digital) — 18
     - [DNI electrónico](#722-dni-electrónico) — 22

## 1. Introducción

Desde siempre, La información es poder. A lo largo de la historia se ha tratado, de una forma u otra, de ocultar información a personas no deseadas. ¿Se ha conseguido? ¿De qué manera?

### 1.1. Criptografía

Debemos distinguir los siguientes conceptos:

- **Criptología:** Es la ciencia de cifrar y descifrar información mediante técnicas especiales, empleándose para hacer ininteligibles los mensajes para receptores no autorizados. Se divide a su vez en:
  - **Criptografía:** Son las técnicas para cifrar y descifrar la información.
  - **Criptoanálisis:** Técnicas y mecanismos para decodificar la información rompiendo los procedimientos de cifrado y recuperar el mensaje original.

¿Pero dónde entra la criptografía en la seguridad? ¿Qué objetivos tiene?

Podemos decir que los principales objetivos de la criptografía son los mostrados en la siguiente figura:

![Principales objetivos de la criptografía](images/figura_01_objetivos_criptografia.png)

### 1.2. Elementos de un sistema criptográfico

Como se puede observar en las imágenes, en un sistema criptográfico podemos distinguir los siguientes elementos:

1. **Información en claro:** Información que queremos cifrar u ocultar. Una vez cifrada se la enviaremos al usuario/sistema receptor.
2. **Algoritmo de cifrado/descifrado:** es la forma en que se va a transformar la información para su cifrado.
3. **Clave:** es la frase que se utiliza para aplicar el algoritmo de cifrado/descrifrado a la información en claro/información cifrada.
4. **Información cifrada:** es el resultado de aplicar el algoritmo de cifrado y la clave a la información en claro.

En algunos libros se separa el punto 2: algoritmo de cifrado y algoritmo de descifrado. Por eso dicen que son 5 elementos los que hay en un sistema de criptografía. Pero los algoritmos son tan parecidos que los consideraremos el mismo.

![Encriptado](images/figura_02a_cifrado_sistema_criptografico.png)

![Desencriptado](images/figura_02b_descifrado_sistema_criptografico.png)

### 1.3. Fortaleza de un algoritmo de cifrado

Se dice que un algoritmo de cifrado es fuerte si un atacante, disponiendo de una información en claro esa misma información cifrada y el algoritmo de cifrado/descifrado no puede (o es computacionalmente muy complejo o costoso) obtener la clave con la que se ha cifrado esa información. 

### 1.4. Un poco de historia

El primer cifrador del que se tiene constancia es de hace unos 2500 años y es la escítala espartana, el cual era un bastón el cual se envolvía en un papel o pergamino y se escribía el mensaje encima. Al desenvolver el pergamino las letras quedaban escritas sin un orden aparente. Para recuperar el mensaje se debía conocer el algoritmo de cifrado/descrifrado (envolver el pergamino en un bastón) y la clave (el diámetro de dicho bastón).

![Escítala](images/figura_03_escitala_espartana.png)

Otro sistema conocido, que data de hace unos 2000 años, es el cifrado César, un sistema basado en el desplazamiento de las letras: dado un mensaje, para cifrarlo se toma una letra y se cambia por otra desplazada un número de posiciones a la derecha en el abecedario. El algoritmo es desplazar a la derecha y la clave el número de letras que hay que desplazar.

Por ejemplo, si queremos cifrar el texto Emosido engañado empleando la clave 3 el texto cifrado sería: HORVLGR HPJDQDGR. Para descifralo se toma cada letra y se aplica el algoritmo con un pequeño cambio: en vez de a la derecha a la izquierda.

![Ejemplo de cifrado con la escítala](images/figura_04_cifrado_escitala.png)

![Discos del cifrado César](images/figura_05_discos_cifrado_cesar.png)

En el primer caso se están intercambiando los caracteres en el mensaje original hasta hacerlo ilegible y en el segundo caso estamos sustituyendo cada carácter por otro diferente.

Reto criptográfico: Desencripta el siguiente texto encriptado empleando cifrado César:

`YÑ QRGPCASVÑANÑ RG YÑ ZÑQFR QR YÑ GRTIFVQÑQ`

Los métodos vistos hasta ahora sufren de un problema, descubierto hace más de 1000 años.

Fue hace unos 1200 años, durante el Califato abasí (Bagdag), cuando el filósofo matemático y criptógrafo Abu Yusuf Yaqub ibn Ishaq al-Sabbah Al-Kindi realizó una análisis textual del Corán, lo que le llevó a la invención de la técnica del análisis de frecuencias, es decir, al descubrimiento de que cada lengua tiene una frecuencia característica de aparición de sus letras, lo que permite romper los cifrados por substitución monoalfabéticos (→Criptoanálisis).

![Frecuencia de aparición de las letras en castellano](images/figura_06_frecuencia_letras_castellano.png)

Para solucionar este problema surgieron los métodos de substitución polialfabéticos, en los que una misma letra puede ser substituida por más de una, rompiendo así su frecuencia de aparición (→Criptografía).

![Ejemplo de polialfabeto](images/figura_07_sustitucion_polialfabetica.png)

Como ejemplo de cifrado de sustitución polialfabético tenemos el cifrado Alberti, del año 1466:

- Similar al cifrado César: rueda móvil.
- Diferencia: la clave se puede cambiar en cualquier momento, por ejemplo tras 3 palabras.
- Se evita el análisis de frecuencias.

![Disco para el cifrado Alberti](images/figura_08_disco_cifrado_alberti.jpg)

![Ejemplo de cifrado Alberti](images/figura_09_ejemplo_cifrado_alberti.png)

Otro ejemplo de cifrado de sustitución polialfabético es el cifrado Vigenère, en el que se emplea una palabra clave que se usará repetidamente para cifrar el mensaje:

1. Se escoge la palabra clave, por ejemplo VAMOS.
2. Se cifra la primera letra del mensaje desplazando el disco interno hasta la primera letra de la clave (V).
3. Se cifra la segunda letra del mensaje desplazando el disco interno hasta la segunda letra de la clave (A).
4. Se sigue haciendo lo mismo letra a letra del mensaje original empleando la siguiente letra de la clave.
5. Al alcanzar el número de letras de la palabra clave, volvemos a su primera letra.

Por ejemplo, empleando el disco del cifrado César y para encriptar la palabra MENSAJE enpleando la palabra clave VAMOS, tendremos:

1. M →H
2. E →E
3. N →Z
4. S →H
5. A →S
6. J →E
7. E →E

Posteriormente, y gracias al empleo de máquinas, los algoritmos se fueron complicando pero en su base subyace el mismo principio. Un ejemplo claro es la máquina ENIGMA de hace unos 80 años en Alemania, cuya foto se puede ver a continuación:

- Estaba compuesta por varios rotores que se utilizaban para establecer la clave que cambiaba cada día.
- Podían establecerse 105456 alfabetos diferentes.
- Fue desencriptada en 1941 y se estima que acortó la guerra 2 años.

![Máquina Enigma](images/figura_10_maquina_enigma.jpeg)

### 1.5. Clasificación de los algoritmos de cifrado

Los algoritmos de cifrado que veremos se pueden clasificar de la siguiente manera:

- Criptografía simétrica.
- Criptografía asimétrica.
- Criptografía híbrida.
- Criptografía cuántica.
- Funciones resumen (Hash).
- Firmas digitales.
- Certificados digitales.

## 2. Criptografía de clave simétrica

Es el tipo de criptografía empleado tradicionalmente y que se pueden ver en la introducción de la unidad. En ella se tiene un algoritmo de cifrado/descifrado y una misma clave para cifrar y descifrar los mensajes. Los algoritmos más empleados realizan transposiciones y sustituciones de bits, bytes y/o bloques de bytes.

Como ventaja tiene que son muy rápidos, ya que las operaciones requeridas se pueden hacer con instrucciones máquinas a nivel de procesador que requieren pocos ciclos de reloj.

![Esquema de cifrado simétrico](images/figura_11_cifrado_simetrico.png)

Como desventajas tenemos:

- Usan la misma clave para cifrar y descifrar, con lo que averiguada una, se conoce la otra.
- La fortaleza de un sistema de cifrado debe depender de la clave y no del algoritmo.
- Cuanto más larga sea la clave más difícil será averiguarla por fuerza bruta.
- el número de claves que se generan en un entorno multiusuario es muy grande ya que cada usuario debería tener una clave distinta para comunicarse con cada integrante de la organización. Si fuese una empresa de 100 empleados el primer empleado debería tener 99 claves distintas y secretas para poder comunicarse con el resto de sus compañeros, el segundo debería tener otras 98 (con el primer empleado ya tiene una generada) para comunicarse con los demás y así sucesivamente. Sería muy complejo de gestionar.
- Un gran inconveniente: ¿cómo intercambiar la clave entre emisor y receptor?

El número de claves posibles crece con la longitud de la clave:

| Tamaño de la clave (bits) | Número de claves posibles |
|---:|---:|
| 8 | $2^8 = 256$ |
| 40 | $2^{40} = 1.099.511.627.776$ |
| 56 | $2^{56} = 72.057.594.037.927.900$ |
| 64 | $2^{64} = 18.446.744.073.709.600.000$ |
| 128 | $2^{128} = 3,4E+38$ |
| 256 | $2^{256} = 1,16E+077$ |
| 512 | $2^{512} = 1,34E+154$ |

En cuanto a la forma de operar, hemos visto que los algoritmos comentados en la introducción trabajan a nivel de caracter, pero los cifradores simétricos hacen lo mismo pero a nivel de bits o bloques de bits:

- **Transposición:** intercambian bits o bytes del mensaje original por ejemplo desplazando bits hacia la izquierda o hacia la derecha.
- **Sustitución:** sustituyen unos bits por otros cuando cambian ceros por unos y viceversa.

Los sistemas de cifrado también se pueden adaptar para cada situación en concreto y por eso podemos diferenciar entre cifrado en bloque y cifrado de flujo.

### 2.1. Cifrado por bloques

![Ejemplo cifrado por bloques](images/figura_12_cifrado_bloques.png)

En este tipo de cifrado se divide el mensaje en claro en bloques de tamaño fijo y se aplica la clave o parte de ella para cifrar cada uno, enviándose después todo unido (por ejemplo cifrar un mensaje para enviarlo por correo electrónico).

Hay que tener en cuenta que cada bloque cifrado tiene el mismo tamaño que el bloque descrifrado y en caso de que la longitud del mensaje no sea múltiplo del tamaño del bloque, se rellenará el mensaje con bits triviales (p. ej. con ceros):

En cuanto al tamaño del bloque, hay que llegar a un compromiso, pues un bloque pequeño (1 a 3 bytes) facilitaría un ataque por estadísticas del lenguaje, mientras que uno grande (p. ej. miles de bytes) supondría un tratamiento no adecuado del texto en claro a cifrar. Lo típico es utilizar bloques de 8 ó 16 bytes, es decir, de 64 o 128 bits.

Además los algoritmos de cifrado en bloque tienen asociados modos de operación, es decir, cómo afecta el cifrado de un bloque n al cifrado del bloque n+1. Dentro de los modos de operación habituales tenemos:

- ECB (Electronic Codebook): El cifrado de un bloque no afecta al siguiente.
- CBC (Cipher Block Chaining): Antes de cifrar un bloque se hace la operación XOR con el bloque anterior cifrado.

A continuación vamos a ver distintos algoritmos de bloque:

#### 2.1.1. DES (*Data Encryption Standard*)

- Utiliza una longitud de clave de 56 bits.
- Utiliza el cifrado por bloques de 64 bits.
- El mensaje cifrado tiene la misma longitud que el mensaje en claro.
- Es inseguro.
- Desde 2002 se recomienda el uso de AES en lugar de DES.

#### 2.1.2. AES (*Advanced Encryption Standard*)

- Es fácil de implementar y requiere poca memoria.
- Utiliza claves de 128, 192 y 256 bits.
- Es el estándar de cifrado del gobierno de EEUU utilizado para encriptar los documentos TOP SECRET con claves de 192 ó 256 bits.
- Utiliza cifrado por bloques con una matriz de 4x4 bytes.

### 2.2. Cifrado de flujo

En este caso, el mensaje se va cifrando a medida que se va generando (p. ej. una conexión ssl contra un servidor o una conversación telefónica) ya que no se puede dividir el mensaje en bloques al no conocerlo por entero.

El cifrado de flujo puede realizar el cifrado de forma incremental y constante.

Utilizan un flujo de clave que se va aplicando al flujo del mensaje.

![Ejemplo de cifrado de flujo](images/figura_13_cifrado_flujo.png)

#### 2.2.1. WEP (*Wired Equivalent Privacy*)

- Utiliza un cifrado de flujo de datos.
- Emplea el algoritmo de cifrado RC4.
- Utiliza claves de 64 y 128 bits (40 y 104 respectivamente más un vector de iniciación).
- Es inseguro y se recomienda utilizar WPA2 (Wi-Fi Protected Access 2), que emplea AES para encriptar los mensajes.

## 3. Criptografía de clave asimétrica

Como vimos en la sección anterior, el gran inconveniente de la criptografía simétrica es el intercambio de la clave entre el emisor y el receptor. La criptografía de clave asimétrica soluciona dicho problema además de permitir más cosas.

Como se puede observar en la figura siguiente, se usan 2 claves: una privada y otra pública. Son dos caras de la misma moneda: 
- A partir de la clave privada se genera una clave pública mediante algoritmos matemáticos complejos. 
- Lo que se cifra con la clave pública solo se puede descifrar con la privada correspondiente. Y lo que se firma con la clave privada se puede verificar con la pública correspondiente.
- La clave privada sólo la conoce un usuario y debe estar a buen recaudo. 
- La clave pública se comparte con todo aquel con quien nos interese comunicarnos de forma segura. 
- El conjunto de claves componen la identidad digital de un usuario o sistema.


![Identidad digital](images/figura_15_identidad_digital.png)

El inconveniente fundamental respecto de los algoritmos simétricos es que son más lentos.

Con esta criptografía podemos garantizar los objetivos de seguridad siguientes:

### Confidencialidad:
Tal y como se puede ver en la imagen siguiente, Mónica cifra el mensaje a enviar con la clave pública de Manuel y se la envía. Sólo Manuel, como poseedor de su clave privada correspondiente, podrá descifrarlo, garantizando la confidencialidad del mensaje. 

![Objetivo: confidencialidad](images/figura_16_confidencialidad_clave_publica.png)

### No repudio:

Se lleva a cabo mediante el proceso conocido como firma digital. Siguiendo con nuestros amigos Mónica y Manuel como ejemplos de emisor/firmante y receptor:

1. Mónica calcula el Hash de los datos originales a firmar: aplicando al mensaje original una función matemática conocida lo convierte en una cadena de texto, llamada "resumen" o hash. Tenéis más info sobre Hashing [en el punto 6](#6-funciones-resumen-hash).
2. Mónica cifra usando su clave privada el hash generado. 
3. Mónica envía a Manuel los datos originales junto con su firma, compuesta por el hash cifrado y algunos metadatos adicionales (como el algoritmo de hash utilizado).
4. Manuel calcula el hash de los datos originales usando el mismo algoritmo de Hashing. Así mismo, descifra con la clave pública de Monica el hash cifrado y compara ambos. 
5. Si coinciden (el hash calculado y el descifrado), el No Repudio está garantizado, ya que el proceso de firma se tuvo que efectuar por Mónica con su clave privada. 


![Objetivo: No repudio](images/figura_17_no_repudio_firma_digital.png)

A continuación veremos una serie de algoritmos de cifrado asimétrico:

### 3.1. RSA (*Rivest, Shamir y Adleman*)

- Es el primer (1979) y más utilizado algoritmo de clave asimétrica.
- Se basa en operaciones con números enteros grandes muy difíciles de factorizar para las computadoras.
- Utiliza claves de entre 1024 y 4096 bits. Se recomienda 2048 como mínimo.
- Sirve para cifrar y firmar.

### 3.2. DSA (*Digital Signature Algorithm*)

- Junto con RSA, uno de los algoritmos asimétricos más empleados.
- Únicamente sirve para firmar, NO para cifrar.
- Requiere más tiempo de cómputo que RSA.

### 3.3. ElGamal

- Se basa en el problema matemático del logaritmo discreto.
- Es un algoritmo seguro y efectivo.
- Sirve para cifrar y firmar.

## 4. Criptografía híbrida

Como hemos visto anteriormente, los sistemas asimétricos son computacionalmente más costosos que los simétricos, por lo que en aplicaciones donde la velocidad sea un factor clave no sirve. Por otro lado, en los sistemas criptográficos de clave simétrica el problema es el intercambio de la clave. Por lo tanto se empleará una mezcla de ambos sistemas, de ahí el nombre de criptografía híbrida:

- Para encriptar las comunicaciones se empleará cifrado simétrico.

- Para intercambiar la clave se empleará cifrado asimétrico.

En la figura 18 puede observarse un esquema de su funcionamiento:
1. Manuel le envía su clave pública a Mónica a través de la red. Al ser pública, no importa que alguien la intercepte; cualquier persona puede tenerla.
2. Protección de la clave mediante cifrado asimétrico 
  - Mónica genera una clave de sesión simétrica.
  - Enviarla a través de la red en claro sería inseguro, así que cifra utilizando la clave pública de Manuel, obteniendo un criptograma de la misma. 
  - Manuel recibe el criptograma con la clave y lo descifra usando su clave privada. De este modo, ambos tienen la misma clave sin haberla expuesto en la red. 
3. Ahora que Mónica y Manuel comparten una clave simétrica para esta sesión (sólo para esta "conversación") pueden usarla para cifrar y descifrar sus mensajes de forma rápida y eficiente. 

El protocolo SSH utiliza este sistema tal y como se muestra en la figura 19:

![Esquema de criptografía híbrida](images/figura_18_criptografia_hibrida.png)

![Esquema de funcionamiento de SSH](images/figura_19_intercambio_claves_ssh.png)

En el protocolo SSH, se emplea el Algoritmo de Intercambio de Claves Diffie-Hellman para crear una clave simétrica. Este algoritmo permite que tanto el cliente como el servidor lleguen a una clave de cifrado compartida que se utilizará en adelante para cifrar toda la sesión de comunicación. Una explicación sencilla de este algoritmo puede verse en el siguiente vídeo: [https://youtu.be/vZToAM4kwjM](https://youtu.be/vZToAM4kwjM).

## 5. Criptografía cuántica

La criptografía cuántica es una rama de la criptografía que utiliza principios de la mecánica cuántica para proteger la información, a diferencia de la criptografía tradicional, que se basa en las matemáticas. Los principios de la mecánica cuántica en los que se basa son los siguientes:

- **Las partículas son inherentemente inciertas:** a nivel cuántico, las partículas pueden existir simultáneamente en más de un lugar, o encontrarse en más de un estado de existencia al mismo tiempo, siendo imposible predecir su estado cuántico exacto.
- **Los fotones se pueden medir aleatoriamente en posiciones binarias:** los fotones, las partículas más pequeñas de luz, se pueden configurar para que tengan polaridades específicas, o espines, que pueden servir como una contraparte binaria para los unos y ceros de los sistemas computacionales clásicos.
- **No se puede medir un sistema cuántico sin alterarlo:** según las leyes de la física cuántica, el acto básico de medir o incluso observar un sistema cuántico siempre tendrá un efecto medible en ese sistema.
- **Las partículas pueden clonarse parcialmente, pero no totalmente:** aunque las propiedades de algunas partículas se pueden clonar, se considera que un clon al 100 % es imposible.

Su aplicación más conocida es el Intercambio Cuántico de Claves (QKD, Quantum Key Distribution), que permite a dos partes generar y compartir una clave secreta de forma segura.

## 6. Funciones resumen (hash)

Una función hash es una función matemática que convierte un conjunto de datos en otro conjunto de longitud fija. Al resultado de una función hash se le denomina resumen, checksum, hash o imagen.

La característica principal de una función hash es que resulta computacionalmente inviable obtener la entrada de la función a partir de su imagen. Por esto no se puede decir que sean funciones criptográficas, porque una vez aplicada sobre unos datos/información/fichero obtendremos un valor pero no tiene una función inversa y, por lo tanto, no podremos obtener los datos/información/fichero original a partir de dicho valor. Son, por tanto, funciones que sirven para obtener una huella digital única de un documento.

$$hash(X) = Y$$

- Longitud(X) = cualquiera
- Longitud(Y) = C (constante para cualquier valor de X)

### 6.1. Características

- Sea cual sea el tamaño de la entrada, siempre producen una salida de la misma longitud.
- El cifrado con hash no utiliza claves.
- El cifrado con hash no es reversible.
- Un código hash que se corresponda con múltiples entradas implica un problema al existir colisiones.

![Una función hash produce un resultado de longitud fija a partir de entradas distintas](images/esquema_hash_multiples_entradas.png)

![Relación entre la entrada y el resultado de una función hash](images/esquema_hash_entrada_salida.png)

### 6.2. Características de una función hash robusta

Debe ser resistente a preimágenes: no se puede calcular una entrada para un hash.

Sobre todo, deben ser resistentes a segunda preimagen: para el hash de una entrada determinada, no se puede modificar la entrada de forma que de el mismo hash.

En el caso del MD5 no se cumple, puesto que dado un documento pdf con una información, por ejemplo una factura que tenga un número de cuenta bancaria, y que tenga un valor en MD5, se podría cambiar ese número de cuenta en el fichero y, modificando los valores de metadatos del fichero pdf, obtener el mismo valor MD5.

Los algoritmos hash no sólo deben prevenir que a partir de un hash se encuentre una preimagen sino que deben evitar que se encuentren 2 entradas que colisionen en un mismo hash.

![Esquema ilustrativo de una colisión entre valores hash](images/esquema_colision_hash.png)

### 6.3. Principales usos de las funciones hash

- Comprobación de la integridad de un fichero.
  - Al descargar ficheros de servidores.
  - Comprobación de alteraciones en ficheros del sistema (sfc).
- Identificación de ficheros.
- Almacenamiento de contraseñas.
- Firma digital.

### 6.4. Firmas digitales

Una firma digital es la asociación matemática entre una clave privada de un usuario o sistema y la función hash de un fichero/información que se quiere firmar. Es un documento con validez legal que asegura que dicho fichero/información es de ese usuario/sistema, ya que el hash estará cifrado con la clave privada del mismo y por lo tanto nadie más ha podido hacerlo.

Se utiliza para verificar la autenticidad del origen de la información.

El hecho de cifrar el resultado de una función hash del fichero y no el fichero en si es debido a la lentitud del sistema de criptografía asimétrica. Se tardaría mucho tiempo y sería muy costoso computacionalmente realizar la firma y comprobarla en el destino.

El esquema de la firma digital puede observarse en la figura 17, donde se cifra todo el documento a modo de ejemplo.

### 6.5. Algoritmos hash

#### 6.5.1. MD5 (*Message-Digest Algorithm 5*)

- Produce códigos hash de 128 bits (16 bytes) representados como 32 caracteres hexadecimales.
- En 2004 se descubrieron colisiones hash para MD5 (=> vulnerable).
- Es muy utilizado en comprobaciones de integridad desde Internet.
- Linux lo utiliza para almacenar las contraseñas de los usuarios.

#### 6.5.2. SHA (*Secure Hash Algorithm*)

- Produce códigos hash de 256, 384 y 512 bits.
- Las versiones actuales de SHA son SHA-1, SHA-2 y SHA-3. SHA-1 se considera inseguro, por lo que se recomienda usar SHA-2 o SHA-3.
- El departamento de seguridad nacional de EEUU recomienda utilizar SHA-2 desde el año 20010 al considerar inseguros MD5 y SHA-1.

## 7. Gestión de claves públicas

Gracias a la criptografía de clave asimétrica una persona o entidad puede tener una identidad digital.

Pero... ¿Cómo sabemos que una identidad digital pertenece a un individuo? ¿Qué nos garantiza que esa clave pública que hemos descargado es de quien dice ser?

Para solucionar este problema tenemos 2 posibles soluciones, una descentralizada y otra centralizada:

1. Redes de confianza.
2. Infraestructura de clave pública (PKI).

### 7.1. Redes o anillos de confianza

Es un modelo descentralizado donde los individuos envían su clave pública a aquellas personas con las que se quieren comunicar. Se basa en que las personas que participan en la red firman entre sí sus claves públicas. Es el modelo que utiliza gpg.

Para firmar una clave pública de otra persona con gpg utilizamos el comando:

```sh
gpg --sign-key KID
```

Para confiar en las claves firmadas por un usuario se usa el comando:

```sh
gpg --update-trustdb
```

![Esquema de funcionamiento de las redes de confianza](images/figura_20_redes_confianza.png)

### 7.2. Infraestructura de clave pública (PKI)

Es un modelo centralizado donde una organización se encarga de mantener una base de datos de claves públicas. Esta organización se encarga de recibir solicitudes, verificar identidades y emitir certificados digitales.

Se puede decir también que PKI es la infraestructura hardware, software, humana y política para realizar comunicaciones digitales seguras mediante certificados digitales y firmas digitales:

- Autenticación de la identidad de las partes.
- Confidencialidad de las comunicaciones.
- Integridad de la información.
- No repudio.

Sus componentes son:

- **Autoridad de certificación (CA):** es una entidad de confianza que se encarga de emitir, gestionar y revocar certificados.
- **Autoridad de registro (RA):** se encarga de verificar los datos de los solicitantes.
- **Autoridad de validación (VA):** se encarga de comprobar la validez de los certificados.
- **Autoridad de sellado de tiempo (TSA):** garantiza la existencia del contenido de un documento en un instante determinado.
- **Repositorio:** donde se almacenan los certificados válidos y revocados (estos últimos muy importantes).

Y su funcionamiento puede observarse en la figura 21:

![Esquema de funcionamiento de la PKI](images/figura_21_componentes_pki.png)

#### 7.2.1. Certificado digital

Un certificado digital es un documento electrónico, emitido mediante una PKI, que garantiza la identidad de un sujeto asociada a su clave pública. Básicamente, un certificado digital asocia una identidad real con una identidad digital:

- Datos del sujeto: nombre, correo electrónico, organización a la que pertenece, puesto...
- Clave pública, algoritmo de generación y longitud.
- Datos de la entidad emisora del certificado.
- Validez.
- Uso para los que fue registrado.

Los certificados se pueden clasificar de la siguiente manera:

- Certificados emitidos a personas físicas:
  - Certificado personal.
  - Certificado profesional (incluye datos de empresa).
- Certificados emitidos a personas jurídicas
- Certificados emitidos a equipos informáticos:
  - Certificados de servidores para cifrado (SSL/TLS).
  - Certificados de equipos para autorizar el acceso a la red.

Existe una estandarización de los certificados recogida en el estándar de certificados X.509, que contiene los siguientes elementos:

- Versión
- Nº de serie
- ID algoritmo
- Emisor
- Validez (desde-hasta)
- Sujeto
- Identificador del sujeto
- Clave pública del sujeto
- Identificador del emisor
- Algoritmo usado para firmar el certificado
- Firma digital del certificado

De la misma forma que tenemos la firma digital para certificar que un documento es de quien dice ser, también hay que garantizar que el certificado no ha sido modificado garantizando su integridad. La forma de realizarlo puede observarse en la figura 22.

![Garantizando la integridad de un certificado](images/figura_22_integridad_certificado_digital.png)

¿Y quién certifica al certificador? Pues ahí es donde entran los certificados autofirmados, puesto que nadie puede certificar al del nivel superior. Estos certificados son los llamados certificado raíz, y pueden observarse en la figura 23.

![Esquema de un certificado raíz](images/figura_23_certificado_raiz_autofirmado.png)

Uso de certificados en las comunicaciones seguras web

Al acceder a un sitio web por HTTPS se utiliza el protocolo seguro de la capa de transporte (TLS).

1. El cliente se pone en contacto con el servidor mediante una URL segura (HTTPS).
2. El servidor envía al cliente su certificado y su clave pública.
3. El cliente comprueba la validez del certificado recibido utilizando el certificado raíz de la autoridad de certificación (debe tenerlo).
4. El cliente y el servidor negocian el tipo de cifrado más potente que ambos pueden emplear.
5. El cliente genera una clave simétrica, la cifra con la clave pública del servidor y se la envía.
6. El servidor descifra el mensaje del cliente con su clave privada y se establece la sesión.
7. Intercambian paquetes cifrados con la clave simétrica.

![Esquema de una conexión HTTPS](images/figura_24_conexion_https_tls.png)

![Mensaje del navegador](images/figura_25_error_certificado_navegador.png)

#### 7.2.2. DNI electrónico

¿Qué proporciona el DNI?

- Autenticación
- Integridad
- No repudio

![Descripción física del DNI electronico](images/figura_26_componentes_dni_electronico.jpeg)
