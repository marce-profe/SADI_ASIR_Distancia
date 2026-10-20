# Autoridad de Certificación(AC)

## Índice

1. [Solicitud de un certificado](#1-solicitud-de-un-certificado)
2. [La Jerarquía de Certificación](#2-la-jerarquía-de-certificación)
3. [Confianza en la AC](#3-confianza-en-la-ac)
4. [No solo firmar, también revocar](#4-no-solo-firmar-también-revocar)
5. [AC de personas y de servidores](#5-ac-de-personas-y-de-servidores)
6. [ACs públicas y privadas](#6-acs-públicas-y-privadas)
7. [Normativa Europea](#7-normativa-europea)
8. [Tipos de certificados](#8-tipos-de-certificados)
   1. [Verificación de datos](#81-verificación-de-datos)
   2. [Finalidad](#82-finalidad)
9. [Y se perdió la confianza](#9-y-se-perdió-la-confianza)
10. [No es certificado bueno todo lo que reluce](#10-no-es-certificado-bueno-todo-lo-que-reluce)
    1. [Certificado SSL Wildcard](#101-certificado-ssl-wildcard)
    2. [Certificados Multidominio (UCC/SAN)](#102-certificados-multidominio-uccsan)
    3. [Conclusión](#103-conclusión)

Imagina la siguiente situación, una empresa crea un carnet de identificación de sus empleados. Dentro de la empresa ese carnet es totalmente válido para identificarse ya que todos lo tienen y lo reconocen.

![](images/ac_certificados/ac_certificados_01.png)

Si un empleado de la empresa, va a un banco a realizar una operación bancaria y le piden que se identifique ¿piensas que le servirá de algo mostrar el carnet de su empresa? NO ¿por qué? Simplemente el cajero no confía en ese tipo de carnet, por tanto le pedirá el DNI y así podrá realizar la operación.

![](images/ac_certificados/ac_certificados_02.png)

Ahora el empleado se va de vacaciones a un país de las antípodas, un policía le para y le pide identificarse. El empleado muestra el DNI español ¿le servirá? Posiblemente NO, ya que un policía no puede conocer todos los tipos de documentos de identidad de todos los países, por lo que le pedirá el pasaporte que es más reconocido a nivel mundial.

¿Entonces por que un documento tipo carnet sirve en ciertas ocasiones y en otras no? ¿Por que una tarjeta VISA es aceptada en todas las tiendas del mundo mientras que si un banco se inventase su propia tarjeta posiblemente no sería aceptada en ninguna tienda fuera de la localidad? 

La palabra clave es CONFIANZA (trust).

Vamos a Internet y visitemos la página www.facebook.com ¿estoy 100% seguro que lo que aparece en pantalla es la web original? ¿será una web idéntica a la original falseada por un ciberdelincuente? ¿Que podemos hacer para saberlo? La clave está en los certificados de seguridad, una especie de carnet de identidad que tiene una web segura y que la identifica. ¿Y quien entrega esos “carnets”, son inventados? No, aquí comienza todo, esos “carnets”, vamos a llamarlos correctamente, CERTIFICADOS, son entregados por algún tipo de organismo, empresa o estado en quien podemos CONFIAR. 

¿Que forma tiene un certificado? Al contrario de un DNI o una tarjeta de crédito que son elementos físicos, básicamente una tarjeta de material plástico que pueden contener una banda magnética o un chip con los datos; los certificados son ficheros de datos (pueden tener distintos formatos) que se guardan en el ordenador o en una memoria USB, por tanto, como ficheros que son se pueden borrar, copiar o robar...

![](images/ac_certificados/ac_certificados_03.png)

![](images/ac_certificados/ac_certificados_04.png)

¿Al inicio de la creación de la empresa PayPal la gente confiaba en ella como lo hace hoy en día? En los inicios de los pagos por Internet, la gente desconfiaba mucho. Y no dejaba de ser gracioso cuando cualquiera entregaba su tarjeta de crédito a un desconocido para pagar,  por ejemplo en un restaurante, y veíamos como el camarero se marchaba con la tarjeta de crédito y volvía al rato con la factura. Durante ese espacio de tiempo, un camarero malintencionado podía hacer una copia exacta de nuestra tarjeta. Hoy la gente ya confía en el pago por Internet, empresas como PayPal son mundialmente conocidas y los usuarios confían en sus servicios. El problema está en como saber si la página que estoy visitando es realmente la de PayPal o es una página falsa. Pues bien, en Internet hay empresas en las que se confía, y que se dedican a firmar certificados para que otras empresas (páginas webs como PayPal) queden debidamente identificadas ante sus clientes. Esa especie de “notarios de Internet” que validan los certificados son las Autoridades de Certificación de Confianza ( trusted certificate authority).

¿Cuantas hay? Muchas repartidas por todo el mundo, algunas más conocidas que otras. De echo cualquiera puede crear su propia Autoridad Certificadora (AC), el problema está en que alguien confíe en ti. Las AC más conocidas las reconoce nuestro navegador, pero no puede conocer a todas, por lo que de vez en cuando, podemos llevar un susto al navegar a un sitio web y de repente nos aparece un aviso invitándonos a abandonar esa página,  ¡Sácame de aquí! ¿Qué hacemos en ese caso? Pues tenemos 2 opciones, cerrar esa página o comprobar si el sitio es verdadero comprobando quien firma su certificado. Si esa firma la ha realizado una AC que nos parece de confianza, aceptamos el certificado y se acabó el problema, la próxima vez el navegador ya reconocerá como legal ese sitio.

![](images/ac_certificados/ac_certificados_05.png)

¿Entonces la solución es aceptar siempre el certificado? NO, por supuesto. Si es un sitio fraudulento puedes caer en alguna trampa que te robe el dinero, contraseñas o te instale algún tipo de malware. 

![](images/ac_certificados/ac_certificados_06.png)

![](images/ac_certificados/ac_certificados_07.png)

De todo esto hay que extraer algunas conclusiones:

- Si en un sitio web tengo que enviar información confidencial como una contraseña, el sitio web debería usar el protocolo HTTPS, en caso contrario hay que dudar del sitio.

- Los sitios web seguros (candado verde) utilizan HTTPS y por tanto certificados firmados por una AC de confianza.

- Hay muchas AC en todo el mundo, el aviso del navegador no tiene por que implicar que estamos ante un sitio falso, pero debemos comprobarlo. Con los sitios más conocidos (google, facebook, etc) no deberíamos tener nunca problema ya que sus certificados están firmados por AC bien conocidas por los navegadores.

- Los certificados, al igual que otro tipo de documento de identidad caducan o pueden ser invalidados, en ese caso se dice que son revocados.

- ¿Puede haber un uso fraudulento de Certificados? Si, se han dado casos de robos de certificados. ¿Entonces? Nada es totalmente seguro en este mundo... Pero con certificados estamos mucho mejor que sin ellos.

  

![](images/ac_certificados/ac_certificados_08.png)

Una autoridad de certificación, certificadora o certificante (AC o CA por sus siglas en inglés Certification Authority) es una entidad de confianza, responsable de emitir (también revocar) los certificados digitales, utilizados en la firma electrónica, para lo cual se emplea el cifrado de clave pública. Jurídicamente es un caso particular de Prestador de Servicios de Certificación. 

La Autoridad de Certificación (AC), por sí misma o mediante la intervención de una Autoridad de Registro, verifica la identidad del solicitante de un certificado antes de su expedición. 

Es importante recordar que el funcionamiento de los certificados y las AC se basa en trabajar con claves asimétricas, es decir, se trabaja con claves públicas y privadas, a esto se conoce como cifrado de clave pública (public key cryptography) o cifrado de dos claves.

Los certificados son documentos (archivos) que recogen ciertos datos de su titular y su clave pública. Pueden estar, o no, firmados electrónicamente por una Autoridad de Certificación utilizando su clave privada. 

¿Esto que quiere decir? Si yo tengo una Web con su certificado donde aparecen los datos de la web y ese certificado es público para que lo pueda leer todo el mundo que visite mi página; si lo firma una AC con su clave privada (nadie más la puede tener), estoy legitimando mi clave pública ya que ha sido firmada por una AC que ha comprobado que esos datos son verdadero. Por tanto los visitantes de mi página pueden confiar de que no están ante una web falsa.

La Autoridad de Certificación legitima ante los terceros que confían en sus certificados la relación entre la identidad de un usuario / organización y su clave pública. La confianza de los usuarios en la AC es importante para el funcionamiento del servicio y justifica la filosofía de su empleo, pero no existe un procedimiento normalizado para demostrar que una AC merece dicha confianza.

¿Que pasa si alguien hace un uso indebido de un certificado? En esos caso una AC puede invalidar un certificado.  Se dice revocar. Un certificado revocado es un certificado que no es válido aunque se emplee dentro de su período de vigencia. Un certificado revocado tiene la condición de suspendido si su vigencia puede restablecerse bajo determinadas condiciones.

## 1. Solicitud de un certificado

El mecanismo habitual de solicitud de un certificado de servidor web a una CA consiste en que la empresa que quiere una web segura, utilizando ciertas funciones del software de servidor web, completa ciertos datos identificativos (entre los que se incluye el localizador URL del servidor) y genera una pareja de claves pública/privada. Esto se puede hacer con un software, como por ejemplo openSSL. 

![](images/ac_certificados/ac_certificados_09.svm)

![](images/ac_certificados/ac_certificados_10.png)

Con esa información el software de servidor crea un fichero que contiene una petición CSR (Certificate Signing Request) en formato PKCS#10 que contiene la clave pública y que se hace llegar a la CA elegida. Esta, tras verificar por sí o mediante los servicios de una RA (Registration Authority, Autoridad de Registro) la información de identificación aportada y la realización del pago, envía el certificado firmado al solicitante, que lo instala en el servidor web con la misma herramienta con la que generó la petición CSR.

En este contexto, PKCS corresponde a un conjunto de especificaciones que son estándares de facto en el campo del cifrado, denominadas estándares de cifrado con clave pública (Public-Key Cryptography Standards).

Con el certificado (.crt) ya firmado, es el momento de colocarlo en la carpeta adecuada para que el servidor web lo utilice junto al protocolo HTTPS. La empresa sube el certificado a su web y a partir de ese momento, cuando un usuario con su navegador visite esa web, recibirá el certificado firmado, y si lo reconoce como correcto, se muestra la página web. Si el certificado no se reconoce el navegador muestra un aviso de seguridad.

## 2. La Jerarquía de Certificación

Las AC a su vez disponen de sus propios certificados públicos, cuyas claves privadas asociadas son empleadas por ellas para firmar los certificados que emiten. La pregunta es ¿quien firma los certificados de una AC? 

Un certificado de AC puede estar autofirmado cuando no hay ninguna AC de rango superior que lo firme. Este es el caso de los certificados de Autoridades Certificadoras Raiz, el elemento inicial de cualquier jerarquía de certificación. 

![](images/ac_certificados/ac_certificados_11.png)

Por tanto las AC raíz son las únicas AC que pueden tener certificados autofirmados por que no hay ninguna otra AC por encima de ellas. Se denomina jerarquía de certificación a una estructura jerárquica de ACs en la que se parte de una AC raíz (autofirmada), y en cada nivel inferior, existen una o más ACs subordinadas que siguiendo la misma política de certificación, pueden firmar certificados de entidad final (servidor web, persona, aplicación de software). Las ACs subordinadas tienen firmados sus certificados por la AC raíz. 

En este modelo de cadena de confianza jerárquico, el certificado raíz es el que validará todos y cada uno de los certificados emitidos por la CA raíz; sin embargo, este certificado no es el que firmará los certificados de suscriptor (o certificados finales), sino que se empleará únicamente para firmar los denominados Certificados Subordinados (Sub-CA), y estos últimos firmarán los certificados de suscriptor (o finales).  

Si un ciberdelincuente consigue la clave privada de un Certificado Raíz, se comprometerían todos y cada uno de los certificados emitidos por toda la jerarquía. 

Por esta razón la clave privada del certificado raíz se encuentra offline, en un dispositivo de seguridad cifrado y con medidas de alta seguridad. 

![](images/ac_certificados/ac_certificados_12.png)

## 3. Confianza en la AC

Una de las formas con las que un usuario establece la confianza en una AC , consiste en la "instalación" en su ordenador (tercero que confía) del certificado autofirmado de la AC raíz de la jerarquía en la que se desea confiar. 

El proceso de instalación en sistemas operativos Windows, puede realizarse haciendo doble clic en el fichero que contiene el certificado (extensión ".crt") e iniciando así el "asistente para la importación de certificados". Por regla general el proceso hay que repetirlo por cada uno de los navegadores que existan en el sistema (Opera, Firefox, etc) y en cada caso con sus funciones específicas de importación de certificados.

Si está instalada una AC en el repositorio de ACs de confianza del navegador, cualquier certificado firmado por dicha AC se podrá validar de forma automática y transparente al usuario, ya que se dispone de la clave pública con la que verificar la firma que lleva el certificado. 

![](images/ac_certificados/ac_certificados_13.png)

Cuando el modelo de CA incluye una jerarquía, es preciso establecer explícitamente la confianza en los certificados de todas las cadenas de certificación en las que se confíe. Para ello, se pueden localizar sus certificados mediante distintos medios de publicación en Internet, pero también es posible que un certificado contenga toda la cadena de certificación necesaria para ser instalado con confianza.

## 4. No solo firmar, también revocar

¿Que pasa si alguien roba certificados o los falsifica? Las AC se encargan de la gestión de los certificados firmados por ellas. Esto incluye las tareas de revocación de certificados, es decir, darlos de baja, ya sea por iniciativa propia o por petición del titular del certificado o cualquier tercero con interés legítimo ante la AC. Se puede hacer por correo electrónico, teléfono o intervención presencial. 

La lista de certificados revocados (CRL, Certificate Revocation List) contiene los certificados que entran en esta categoría, por lo que es responsabilidad de la AC publicarla y actualizarla debidamente. Por otra parte, otra tarea que debe realizar una CA es la gestión asociada a la renovación de certificados por caducidad o revocación.

Si la AC emite muchos certificados, corre el riesgo de que sus CRL sean de gran tamaño, lo que hace poco práctica su descarga para los terceros que confían. Por ese motivo desarrollan mecanismos alternativos de consulta de validez de los certificados, como servidores basados en los protocolos OCSP y SCVP.

Online Certificate Status Protocol (OCSP) es un método para determinar el estado de vigencia de un certificado digital X.509 usando otros medios que no sean el uso de CRL (Listas de Revocación de Certificados). Los mensajes OCSP se codifican en “ASN.1” y habitualmente se transmiten sobre el protocolo HTTP. La naturaleza de las peticiones y respuestas de OCSP hace que a los servidores OCSP se les conozca como "OCSP responders".

Como ejemplo, vamos a ver como se comprueban los certificados firmados por la AC Camerfirma utilizando OPENSSL:

```
# openssl ocsp -issuer CACamerfirma.pem -serial 0x0F0B -nonce -url http://ocsp.camerfirma.com -CAfile VA-root.pem -VAfile VA-ocspSign.pem
```

![](images/ac_certificados/ac_certificados_14.png)

La respuesta puede ser algo parecido a esto:

```
Response verify OK 0x0F0B: revoked
```

```
This Update: Aug 25 08:46:13 2005 GMT
```

```
Next Update: Aug 25 08:51:13 2005 GMT
Reason: superseded
Revocation Time: Dec 23 15:27:46 2004 GMT
```

Debido al gran número de entidades certificadoras existentes, y a pesar de las medidas de seguridad que emplean para la correcta verificación de personas físicas y jurídicas, existe el riesgo de que una AC emita un certificado a un defraudador con una identidad falsa. Como no existe un registro de qué certificados han sido emitidos por cada AC, no es fácil detectar qué casos se han filtrado de manera fraudulenta o qué certificados refieren a un nombre igual o muy parecido al de otra entidad. Para evitar este tipo de problemas, Google ha lanzado la iniciativa “certificate transparency”, que registra todos los certificados emitidos por las AC a través de unos ficheros de auditoría  criptográficamente infalsificables, lo que puede ayudar a combatir el phishing.

Certificate Transparency crea un registro criptográficamente seguro de cada certificado emitido para cada dominio. Los propietarios de un determinado dominio, pueden buscarlo en el log público para saber si se ha emitido un certificado falso, o ha habido algún tipo de error humano al emitir un certificado nuevo. Además, uno de los puntos fuertes de este método es que los dueños de los dominios, también pueden saber qué AC ha emitido el certificado falso.

![](images/ac_certificados/ac_certificados_15.png)

Cuando una AC emite un certificado digital de un determinado dominio, la AC debe enviar el certificado a uno o varios servidores de registro de Certificate Transparency. Este servidor de registro debe responder con una marca de tiempo certificada y firmada (SCT), confirmando que efectivamente el certificado nuevo se agregará a la lista de certificados conocidos. La SCT se integra directamente en el propio certificado digital, y lo entrega al navegador para que lo compruebe. El SCT es una especie de justificante indicando que ese certificado está dado de alta en el registro público.

Uno de los aspectos negativos de Certificate Transparency está, en que si por ejemplo, estamos creando un nuevo sitio web para un proyecto que aún no es público, si creamos un certificado digital automáticamente aparecerá el nombre del nuevo dominio en el registro público. Además, este registro también podría exponer servidores que queremos mantener en privado, de esta forma, tendríamos que evitar dar de alta dicho certificado en Certificate Transparency.

Imaginemos que vamos a abrir un portal de vídeos en RedesZone, con el subdominio videos.redeszone.net, y que queremos un certificado digital para ese dominio en concreto. Si usásemos Certificate Transparency, nuestra competencia podría ver que tenemos un subdominio nuevo.

## 5. AC de personas y de servidores

Los certificados de "entidad final" a veces designan personas para la firma digital (y entonces se habla de "certificados cualificados") y a veces identifican servidores web (los certificados se emplean dentro del protocolo SSL para que las comunicaciones se protejan con un cifrado robusto).

## 6. ACs públicas y privadas

Una AC puede ser pública o privada (una empresa). 

Una AC privada es una empresa que se dedica a firmar certificados para otros. El problema que tiene esa empresa es hacerse lo suficientemente popular para que la gente confíe en ellos y que los navegadores la integren dentro de las AC conocidas. Unas buenas campañas de marketing y acuerdos con navegadores pueden allanar el camino.

Los certificados de una AC (certificados raíz) pública pueden o no estar instalados en los navegadores pero son reconocidos como entidades confiables dentro de la zona donde operan, frecuentemente en función de la normativa del país. 

Las ACs públicas emiten los certificados para la población en general, aunque a veces están focalizadas hacia algún colectivo concreto. 

## 7. Normativa Europea

Se ha establecido un marco común aplicable a todos los países de la Unión Europea por el que el nivel de exigencia que supone la normativa sobre firma electrónica implica que los Prestadores de Servicios de Certificación que emiten certificados cualificados son merecedores de confianza por cualquier tercero que confía y sus certificados otorgan a la firma electrónica avanzada a la que acompañan el mismo valor que tiene la "firma manuscrita" o "firma ológrafa".

## 8. Tipos de certificados

Un certificado en un sitio web cumple 2 funciones, por un lado la autenticación del sitio y por otro cifrar las comunicaciones con los clientes. El cifrado se puede hacer con un certificado autofirmado (gratis), el problema es que a los navegadores no les gustan, lo cual no deja de ser un comportamiento que llama la atención teniendo en cuenta que si entras en un sitio cualquiera sin cifrado no emiten ningún tipo de aviso, por lo que dan a entender que prefieren un sitio sin cifrado que uno cifrado con certificado autofirmado. Pero esto se entiende si pensamos que los ciberdelincuentes intentan suplantar sitios seguros con certificados autofirmados.

Hay distintos tipos de certificados, según el criterio que utilicemos de clasificación basado en el tipo de verificación de los clientes que quieren obtener un certificado.

### 8.1 Verificación de datos

- Certificados de Clase 1 (DV Domain Validated, validación de dominio): son los certificados más fáciles de obtener e involucran pocas verificaciones de los datos que figuran en él: sólo el nombre del sitio y la dirección de correo electrónico del titular. Solo demuestra que la persona que obtuvo el certificado tienen acceso a la cuenta de correo electrónico del contacto administrativo registrado del sitio. Ideales para usuarios particulares.

- Certificados de Clase 2: en los que la Autoridad Certificadora comprueba además el documento de identidad o permiso de conducir que incluya fotografía, el número de la Seguridad Social y la fecha de nacimiento del titular. 

- Certificados de Clase 3 (OV Validación de la Organización): en la que se añaden a las comprobaciones de la Clase 2 la verificación de crédito de la persona o empresa mediante un servicio del tipo Equifax, Datacredito. Ideal para empresas, ONG e instituciones educativas. 

- Certificados de Clase 4 (EV Extended Validation, validación extendida).: a todas las comprobaciones anteriores se suma la verificación del cargo o la posición de una persona dentro de la organización. Ideal para comercios, grandes empresas, bancos y gobiernos.

Si alguien decide adquirir un certificado, verá que tienen diferentes precios en función de las comprobaciones que se realizan. Cuantas más comprobaciones, más seguros estarán los clientes de con ese certificado. Los certificados DV (Domain Validated, validación de dominio) son los más baratos, incluso empiezan a ser gratuitos.  Pero hay formas más seguras de certificados TLS: OV (Validación de la Organización) y EV (Extended Validation). 

Un certificado de OV, además de demostrar que el solicitante tenga control administrativo del dominio, la CA debe verificar el nombre y dirección del solicitante utilizando fuentes de información confiables. La CA también debe confirmar la autenticidad de la solicitud del certificado a través de algún medio de comunicación confiable con la organización (es decir, debe comprobar que el solicitante del certificado es un empleado/agente autorizado dentro de la organización suscriptora). 

Para certificados expedidos a personas, la AC deberá verificar la identidad del individuo mediante una identificación con foto, emitida por el Gobierno. Un certificado EV requiere aún más investigación y mayor gasto.

En la imagen, en la parte superior hay un certificado EV; el del centro un DV y en la parte inferior es un sitio sin certificado SSL/TLS.
![](images/ac_certificados/ac_certificados_16.jpg)


El problema está en que el usuario desconoce estos tipos de certificados y les da igual uno que otro ya que la experiencia final es la misma. Por esta razón los navegadores intentan destacar y diferenciar el tipo de certificado usando iconos como candados y barras de direcciones de color verde.

Lo que debe quedar claro es que para el cifrado de las comunicaciones y navegación web, cualquiera de ellos es válido.

### 8.2 Finalidad

- Certificados SSL para cliente: mediante el protocolo Secure Socket Layer, dirigido a una persona física. 

- Certificados SSL para servidor: usados para identificar a un servidor ante un cliente en comunicaciones mediante SSL. 

- Certificados S/MIME: usados para servicios de correo electrónico firmado y cifrado, que se expiden generalmente a una persona física. 

- Certificados para la firma de código: usados para identificar al autor de ficheros o porciones de código en cualquier lenguaje de programación que se deba ejecutar en red (Java, JavaScript, CGI, etc). 

- Certificados para AC: se usa por el software cliente para determinar si pueden confiar en un certificado cualquiera, accediendo al certificado de la AC y comprobando que ésta es de confianza. 

## 9. Y se perdió la confianza

Si queremos un certificado para un sitio web debemos buscar una Autoridad de Certificación (CA) que nos ofrezca confianza, en especial para los navegadores web. Pero la confianza en una CA es tener fe en que la empresa trabaja de forma honesta. A partir del año 2017 La CA WoSign dejará de ser confiable en los principales navegadores web. ¿Por qué?

El motivo es que WoSign expidió un certificado SSL para uno de los dominios de Github sin la debida autorización. ¿Te imaginas conseguir que una CA te firme un certificado para tu sitio web como si fueras Google o Facebook?

Un miembro del equipo de seguridad de Google Chrome, investigó y llegó a la conclusión de que WoSign, intencionadamente emitió certificados falsos vulnerando los estándares de una CA. Mozilla y su comunidad de seguridad analizaron a fondo WoSign y descubrieron que al menos tenía otros 14 problemas de seguridad.

## 10. No es certificado bueno todo lo que reluce

El primer paso es comprobar que estamos en una página web legítima. Esto es especialmente importante en sitios que prestan servicios en los cuales necesitamos credenciales (nombres de usuario y contraseñas) o que manejamos información personal o financiera. Si introducimos esos datos en una página “falseada” (phishing) vamos a “entregar” información importante a los ciberdelincuentes, siendo las posibles consecuencias robos de identidad o pérdidas económicas.

Una página web que exija una autenticación o bien que recoja información personal y/o  financiera siempre ha de estar cifrada para asegurarnos de que la información que enviamos llega al servicio que tiene que llegar sin que nadie pueda interpretarlo.

Para ello, tenemos que fijarnos cuando entramos en un sitio web en el cual tenemos que introducir usuario/contraseña o datos personales/financieros, que ésta tenga un certificado de seguridad. En las páginas web cifradas los navegadores muestran un candado y en la URL aparece el protocolo HTTPS, además cuando hacemos clic en el certificado, se nos muestra el dominio (url) donde estamos (certificado normal) y a que empresa pertenece ese dominio (certificado EV, Extended Value).

![](images/ac_certificados/ac_certificados_17.png)

Ejemplo de certificado estándar

![](images/ac_certificados/ac_certificados_18.png)

Ejemplo de certificado EV

Con un ejemplo práctico lo entenderemos mejor. Si por ejemplo queremos acceder al servicio PayPal, comprobaremos que tiene certificado y de no ser así, habría que abandonar la página web, ya que no estaríamos en el sitio web oficial.

![](images/ac_certificados/ac_certificados_19.png)

Tiene certificado: Seguimos comprobando

No tiene certificado por tanto no seguimos, cerramos la página. No hay que dejarse engañar por las apariencias de las páginas. Fíjate que el dominio no es “paypal.com”, en este fraude están utilizando como dominio “contacto-paypal.com”

![](images/ac_certificados/ac_certificados_20.png)

Pero no vale con tener certificado. Además de tener un certificado, éste tiene que indicar que estás en la página oficial de PayPal y no en otra aunque sea parecida.

Ejemplo 1: Tiene certificado: hacemos clic en el candado para ver el titular del certificado.

![](images/ac_certificados/ac_certificados_21.png)

Aparece PayPal que es la página en la que queremos estar: es la legítima.

![](images/ac_certificados/ac_certificados_22.png)

Ejemplo 2: Tiene certificado: hacemos clic en el candado para ver el titular del certificado.

![](images/ac_certificados/ac_certificados_23.png)

El certificado es para “PaiPal, Inc”, que no es PayPal, estamos en una página que no es de PayPal. Esta técnica se usa para engañar al usuario con nombres que se escriben parecidos o que al pronunciarse suenan igual (Typosquatting).

![](images/ac_certificados/ac_certificados_24.png)

Hasta ahora los ciberdelincuentes, no solían usar certificados en sus páginas web fraudulentas, debido en parte a su coste económico, el tiempo empleado y sobre todo porque “suficientes” víctimas picaban en el engaño sin necesidad de él. Pero estamos comenzando a ver en Internet, tiendas fraudulentas que a la hora de pedir datos personales y de pago a los usuarios, usan formularios con certificados, en unos casos certificados gratuitos (empresas como [StartCom](https://www.startssl.com/), [Let’s Encrypt](https://letsencrypt.org/), [WoSign](https://www.wosign.com/english/price.htm) los ofrecen), y en otros casos usan servicios como Google Forms que usa su propio certificado, por eso es tan importante comprobar el titular del certificado.

Si quiero acceder a iCloud, el certificado de seguridad debe estar a nombre de Apple, nunca a nombre de Google o cualquier otra entidad.

Como veréis en la imagen a continuación, la página si es de Apple, podríamos introducir el nombre de usuario y la contraseña tranquilamente ya que estamos en el sitio que queremos estar.

![](images/ac_certificados/ac_certificados_25.png)

Sin embargo, en esta otra captura, se ve como la página no es de Apple, aunque el aspecto visual sea idéntico lo que cuenta es el titular del certificado, en este caso pone “docs.google.com”, por lo tanto, no introduciremos las credenciales de acceso al servicio.

![](images/ac_certificados/ac_certificados_26.png)

![](images/ac_certificados/ac_certificados_27.png)

![](images/ac_certificados/ac_certificados_28.png)

Como curiosidad, si alguien crea un formulario con Google Forms, el programa añade de forma automática una coletilla muy interesante: “Nunca envíes contraseñas a través de Formularios de Google”.

![](images/ac_certificados/ac_certificados_29.png)

### 10.1 Certificado SSL Wildcard

Protegen la dirección URL de un sitio web, así como también un número ilimitado de sus subdominios. 

Por ejemplo, un certificado Wildcard individual (*.ejemplo.es) puede proteger a estas 3 URL:  www.ejemplo.com, blog.ejemplo.com y tienda.ejemplo.com. 

Los sitios “www.asturias.com”, “intranet.asturias.com”, “delegados.asturias.com” pueden estar bajo un certificado wildcard a nombre de “*.asturias.com”

Los certificados Wildcard protegen los sitios web de manera similar que los certificados SSL tradicionales, y las solicitudes se procesan utilizando los mismos métodos de validación. Sin embargo, algunos servidores web podrían requerir una dirección IP exclusiva para cada subdominio en el certificado Wildcard. Hay que tener en cuenta que estos certificados son bastante más caros que uno individual.

### 10.2 Certificados Multidominio (UCC/SAN)

También se conocen como certificados para comunicaciones unificadas (UCC) o SAN, Asunto Nombres alternativos. Estos certificados permiten añadir seguridad SSL a múltiples dominios (diferentes) mediante un único certificado SSL. 

Un mismo certificado sirve para varios “nombres comunes” totalmente diferentes. No es lo mismo que usar “Wildcard” donde con un mismo certificado verificamos varios subdominios.

Se trata de la opción más cómoda y barata cuando se quieren proteger dominios con diferentes nombres bajo un mismo certificado. Se puede usar para asegurar un máximo de 25 nombres diferentes de dominio completo. Por ejemplo un certificado a nombre de “miempresa.com” podría cubrir además los sitios www.miempresa.es, www.mitiendaonline.com, uno.almacen.com.

- ![](images/ac_certificados/ac_certificados_30.png)

En la siguiente imagen se está comprobando ([https://www.digicert.com/es/ayuda/](https://www.digicert.com/es/ayuda/)) la validez del certificado para el sitio “[www.elcomercio.es](http://www.elcomercio.es/)”.  Se ve que el nombre común (Common Name) pertenece “vocento.com” pero vemos que protege también (Subject Alternative Names) a “*.leonoticias.com”, “lavozdigital.es”, etc

![](images/ac_certificados/ac_certificados_31.png)

### 10.3 Conclusión

Si en una web tenemos que introducir credenciales (nombre de usuario y contraseña), datos personales o datos financieros, solo tenemos que hacerlo si:

“TIENE CERTIFICADO Y EL TITULAR DEL CERTIFICADO ES QUIEN DICE SER”

Esta comprobación nos evitará problemas de phishing y una parte muy importante de los timos en tiendas falsas.  En la actividad en Internet, es la primera barrera de protección y posiblemente la más importante.