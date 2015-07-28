---------------------------------------------
 RESUMEN INSTALACIÓN TOMCAT + SOAP       --
 Info obtenida de:                       --     
 http://www.soapuser.com                 --
---------------------------------------------

---------------------------------------------
-- AL GRANO (si todo va bien) ---------------
---------------------------------------------

- Extraer la carpeta soap.rar en c:\soap
- Abrir Eclipse. Cerrar todos los proyectos.
  - Nuevo Proyecto de Java: 
      Nombre:      SOAP
      From Source: C:\soap\soapuser-1.0\src

  - Por si las moscas comprobar JDK. Habría que usar para el Java Compiler 1.3, yo uso 1.4

  - Necesitamos las siguientes librerías para el proyecto:

    * SOAP :     soap\tools\soap-2_2\lib\soap.jar
    * JAVAMAIL : soap\tools\javamail-1.2\mail.jar
    * JAF :      soap\tools\jaf-1.0.1\activation.jar
    * XERCES :   soap\tools\xerces-1_2_3\xerces.jar (ESTE DEBE ESTAR ANTES DE PARSER.JAR)
    * TOMCAT :   soap\jakarta-tomcat-3.2.x\lib\ant.jar
                 soap\jakarta-tomcat-3.2.x\lib\jasper.jar
                 soap\jakarta-tomcat-3.2.x\lib\jaxp.jar
                 soap\jakarta-tomcat-3.2.x\lib\parser.jar (NO LO TENGO, USO CRIMSON)
                 soap\jakarta-tomcat-3.2.x\lib\servlet.jar
                 soap\jakarta-tomcat-3.2.x\lib\webserver.jar
  - Compilar Proyecto

- Para arrancar Tomcat desde Eclipse:
  Open Run Dialogue ...
  Java Application
  Pestaña Main:
    Proyect : SOAP
    Main Class: org.apache.tomcat.startup.Tomcat
  Pestaña Arguments:
     -Dtomcat.home="C:\soap\jakarta-tomcat-3.2.4"
  Pestaña JRE: 1.4.2

  - Arrancarlo desde Eclipse. Debe salir en la consola:
    2001-07-24 01:18:15 - ContextManager: Adding context Ctx( /quotation )

- Debuggear un servicio:
  - Ejecutar el tunnel: (es un tunnel desde el puerto 5555 al 8080)
    C:\soap\tools\soap-2_2\tunnel.bat


  - Y desde eclipse:

    Open Run Dialogue
    Java Application (Name: Test WS GetAllQuotions)
    Main Class: com.soapuser.soap.client.quotation.GetAllQuotations
    Program Args: http://localhost:5555/soap/servlet/rpcrouter

  --> Ejecutarlo


-----------------------------------------------------------------------
-- SI AL GRANO NO VA BIEN, ESTO ES LO QUE SE DEBE IR COMPROBANDO    ---
-----------------------------------------------------------------------

---------------------------------------------
-- PARTE SERVIDORA: INSTALACIÓN DE TOMCAT  --
---------------------------------------------

- Crear carpeta vacía c:/soap

- apuntar JAVA_HOME al jdk, debería ser C:\jdk1.3.1 
En mi caso es C:\j2sdk1.4.2_16

- Instalar tomcat (rutas sin espacios en blanco) en:
C:\soap\jakarta-tomcat-3.2.4

(Para dicha tarea se baja la última version binaria de 3.2 desde 
http://archive.apache.org/dist/tomcat/tomcat-3/archive/v3.2.4/bin/

- Crear el siguiente fichero: MyStartup.bat
C:\soap\jakarta-tomcat-3.2.4\bin\MyStartup.bat

set JAVA_HOME=C:\j2sdk1.4.2_16
set TOMCAT_HOME=C:\soap\jakarta-tomcat-3.2.4
%TOMCAT_HOME%\bin\startup.bat

- Ejecutar MyStartup.bat

- Ver si tomcat esta corriendo en:
http://localhost:8080/index.html

- Comprobar si van los jsp en:
http://localhost:8080/examples/jsp/index.html

- Comprobar si van los servlets en:
http://localhost:8080/examples/servlets/index.html


----------------------------------------------
-- INSTALACIÓN DE SOAP EN TOMCAT -------------
----------------------------------------------

- Meter en c:\soap\tools:
 * soap-bin-2.2.zip
 * javamail 1.2
    http://www.oracle.com/technetwork/java/javamail-1-2-142894.html

 * JAF,i.e. JavaBeans(TM) Activation Framework 1.0.1 (yo he conseguido 1.0.2)
    version 1.1 --> http://www.oracle.com/technetwork/java/jaf11-139815.html
    version 1.0.2 --> http://www.oracle.com/technetwork/java/jaf102-139581.html

 * Xerces-J-bin.1.2.3.zip (es importante que sea esa versión)

- Necesitamos:
 * Copiar soap.war desde C:\soap\instaladores\soap-2.2\webapps a
    C:\soap\jakarta-tomcat-3.2.4\webapps
    
- Dar acceso a tomcat al SOAP haciendo lo siguiente:
 * Modificar MyStartup.bat dejandolo asi:

set JAVA_HOME=C:\j2sdk1.4.2_16
set TOMCAT_HOME=C:\soap\jakarta-tomcat-3.2.4
set CLASSPATH=C:\soap\tools\soap-2_2\lib\soap.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\javamail-1.2\mail.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\jaf-1.0.2\activation.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\xerces-1_2_3\xerces.jar
%TOMCAT_HOME%\bin\startup.bat

 * IMPORTANTE: HAY QUE MODIFICAR tomcat.bat para que tome primero xerces.jar en vez de parser.jar
  Donde pone: 
  set CP=%CP%;%CLASSPATH%
  hay que poner:
  set CP=%CLASSPATH%;%CP%

- Reiniciar tomcat, invocando:
  shutdown.bat
  MyStartup.bat

- Comprobar que en la consola sale lo siguiente: 
    ContextManager: Adding context Ctx( /soap )

- Comprobar en el navegador:
	http://localhost:8080/soap/servlet/rpcrouter

		Debe salir el siguiente mensaje:
				
				SOAP RPC Router

				Sorry, I don't speak via HTTP GET- you have to use HTTP POST to talk to me.


-----------------------------------------------
-- DEPLEGAR UN SERVICIO DE EJEMPLO (DEPLOY) ---
-----------------------------------------------

- Para ver los servicios desplegados, ver este fichero (sólo existe si ya hay servicios deplegados):
C:\soap\jakarta-tomcat-3.2.4\webapps\soap\DeployedServices.ds

- Hay 2 maneras de hacer el despliegue:
 1.) Manual: 
   - Ir a http://localhost:8080/soap/admin/index.html
   - Es fácil de usar, pero no es práctico se hay que repetirlo cada vez
 2.) Automático creando un script:
   - Usando la utilidad java org.apache.soap.server.ServiceManagerClient
   - Vamos a realizar el ejemplo del "addressbook"
     Ir a
     C:\soap\tools\soap-2_2\samples\addressbook
     En dicha ruta esta
     DeploymentDescriptor.xml
   - Creamos el script del despligue: MyDeployer.bat

set JAVA_HOME=C:\j2sdk1.4.2_16
set CLASSPATH=C:\soap\tools\soap-2_2\lib\soap.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\javamail-1.2\mail.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\jaf-1.0.2\activation.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\xerces-1_2_3\xerces.jar
java org.apache.soap.server.ServiceManagerClient http://localhost:8080/soap/servlet/rpcrouter deploy %1
pause

   - Dejamos MyDeployer.bat en la siguiente ruta:
     C:\soap\tools\soap-2_2\MyDeployer.bat

   - Modificamos MyStartup.bat para dar acceso a Tomcat a los servicios de ejemplo:

   - Parar e Iniciar Tomcat

   - Ejecutar el script de despligue:

> cd C:\soap\tools\soap-2_2
> MyDeployer.bat C:\soap\tools\soap-2_2\samples\addressbook\DeploymentDescriptor.xml

   - Ahora todos los servios del addressbook estan inluidos en el urn:AddressFetcher
   - Para verlo ir a la siguiente pagina:
     http://localhost:8080/soap/admin/index.html
     Vemos que agrupa los métodos siguientes:
     getAddressFromName, addEntry, getAllListings, putListings


-----------------------------------------------
-- COMPROBAR UN SERVICIO DE EJEMPLO         ---
-----------------------------------------------

- Para comprobar el servicio creado hacemos el siguiente script (carga los classpath y ejecuta el java)

set CLASSPATH=C:\soap\tools\soap-2_2\lib\soap.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\javamail-1.2\mail.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\jaf-1.0.2\activation.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\xerces-1_2_3\xerces.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\soap-2_2
java samples.addressbook.GetAddress http://localhost:8080/soap/servlet/rpcrouter "John B. Good"
pause

- Guardamos el script en la siguiente ruta:
C:\soap\tools\soap-2_2\getAddress.bat

- Lo ejecutamos:

> cd C:\soap\tools\soap-2_2
> getAddress.bat


Si todo ha ido correctamente nos debe devolver lo siguiente:

123 Main Street
Anytown, NY 12345
(123) 456-7890


-------------------------------------------------------
-- INSTALACIÓN DE TcpTunnelGui ------------------------
-------------------------------------------------------

Esta utilidad sirve para "espiar" lo que se manda y recibe desde/hacie el servidor/cliente
Esta incluido en soap.jar

- Creamos un tunel que escucha el puerto 5555 y lo redireccione al 8080:

Win32 script : tunnel.bat (C:\soap\tools\soap-2_2\tunnel.bat)

  set CLASSPATH=C:\soap\soap-2_2\lib\soap.jar
  java org.apache.soap.util.net.TcpTunnelGui 5555 localhost 8080

- Al ejecutar un servicio, en vez de madar la info al 8080, ahora lo mandamos al 5555 para poder espiarlo con el tunel

Win32 script : getaddress.bat

set CLASSPATH=C:\soap\tools\soap-2_2\lib\soap.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\javamail-1.2\mail.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\jaf-1.0.2\activation.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\xerces-1_2_3\xerces.jar
set CLASSPATH=%CLASSPATH%;C:\soap\tools\soap-2_2
java samples.addressbook.GetAddress http://localhost:5555/soap/servlet/rpcrouter "John B. Good"
pause

- Ahora al ejecutar un servicio contra el puerto 5555 (si previamente hemos ejecutado el tunel) saldrán dos ventanas: una con los request y otra con los response


-----------------------------------------------------
-- ESCRIBIR NUESTROS PROPIOS WEBSERVICE -------------
--            usando ECLIPSE
-- EJEMPLO: Quotation Database Service  -------------
--        C:\soap\soapuser-1.0          -------------
-----------------------------------------------------


- 3 Métodos: 

  Quotation[] getAllQuotations ( );
  String[] getQuotationsByAuthor ( String author );
  void submitQuotation ( String author, String text );

- Tipo Dato:

  Quotation
  {
       String author;
       String text;
  }

- Abrir Eclipse: 
  - Nuevo Proyecto de Java: 
      Nombre:      SOAP
      From Source: C:\soap\soapuser-1.0\src

  - Por si las moscas comprobar JDK. Habría que usar para el Java Compiler 1.3, yo uso 1.4

  - Servidor esta en:
    package com.soapuser.soap.server.quotation;
       
       - QuotationDB.java : implementa los 3 métodos, que serán públicos. Los demás privados.
       - Quotion.java : es Java Bean. Inteligencia. Privado. Setters y Getters.
       - QuotationDBInitServlet.java : Servlet que pasa los datos a QuotionDB.java. Sirve para consistencia de BBDD.

  - Cliente esta en:
    package com.soapuser.soap.client.quotation;

  - Necesitamos las siguientes librerías para el proyecto:

    * SOAP :     soap\tools\soap-2_2\lib\soap.jar
    * JAVAMAIL : soap\tools\javamail-1.2\mail.jar
    * JAF :      soap\tools\jaf-1.0.1\activation.jar
    * XERCES :   soap\tools\xerces-1_2_3\xerces.jar (ESTE DEBE ESTAR ANTES DE PARSER.JAR)
    * TOMCAT :   soap\jakarta-tomcat-3.2.x\lib\ant.jar
                 soap\jakarta-tomcat-3.2.x\lib\jasper.jar
                 soap\jakarta-tomcat-3.2.x\lib\jaxp.jar
                 soap\jakarta-tomcat-3.2.x\lib\parser.jar (NO LO TENGO, USO CRIMSON)
                 soap\jakarta-tomcat-3.2.x\lib\servlet.jar
                 soap\jakarta-tomcat-3.2.x\lib\webserver.jar
  - CompilaloYa!!!


-------------------------------------------------------
-- ESCRIBIR UN DEPLOYMENT DESCRIPTOR       ------------
--     (Descriptor de Despliegue)          ------------
--      DeploymentDescriptor.xml           ------------
-------------------------------------------------------

Ruta:
/SOAP/com/soapuser/soap/server/exchangeAgency/DeploymentDescriptor.xml



<isd:service xmlns:isd="http://xml.apache.org/xml-soap/deployment"
               id="urn:QuotationService">

      <isd:provider type="java"
                    scope="Application"
                    methods="getAllQuotations getQuotationsByAuthor submitQuotation">
            <isd:java class="com.soapuser.soap.server.quotation.QuotationDB"
                         static="false"/>
      </isd:provider>

      <isd:faultListener>org.apache.soap.server.DOMFaultListener</isd:faultListener>

      <isd:mappings>
          <isd:map encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"
                   xmlns:x="urn:QuotationService"
                   qname="x:quotation"
                   javaType="com.soapuser.soap.server.quotation.Quotation"
                   java2XMLClassName="org.apache.soap.encoding.soapenc.BeanSerializer"
                   xml2JavaClassName="org.apache.soap.encoding.soapenc.BeanSerializer"/>
      </isd:mappings>

</isd:service>






    * id="urn:QuotationService" : This is where you specify the URN of the service. You can choose any URN - but it will need to be made known to the client.

    * scope="Application" : The scope refers to the lifetime of the service object (in our case the QuotationDB object) and it can take one of three values. In this way you can specify to the SOAP servlet how long the service object should stay alive. 
     --> Specifying Request means that the object will only live for the duration of the service invocation. 
     --> Specifying Session means that the object will remain alive as long as the http session that created it (the object is available only to that http session). 
     --> We have specified Application to indicate that we want the service object to be instantiated once and that everyone should share this object from then on. This makes sense as our service class represents a shared database of quotations where by "shared" we mean shared across all invocations and http sessions.
   
    * methods="getAllQuotations getQuotationsByAuthor submitQuotation" : This is simply where you specify your service method names.

    * class="com.soapuser.soap.server.quotation.QuotationDB" : The fully qualified classname of the implementing class (note that following this, you can specify static as true if the service methods are defined static in the implementing class).

    * <isd:mappings> : In this section we are specifying details of the complex types used. Note that you can have many complex types as you like (as was the case in the addressbook example). In this case you would simply add more <isd:map ... /> elements.

    * xmlns:x="urn:QuotationService" : This field is the namespace of the XML element representing the complex type. You can use the URN though this is no way a must.

    * qname="x:quotation" : This is the name of the XML element representing the complex type.

    * javaType="com.soapuser.soap.server.quotation.Quotation" : This is the fully qualified classname of the class implementing the complex type as a java-bean.





-------------------------------------------------------------------
--  Arrancar Tomcat desde Eclipse                               ---
-------------------------------------------------------------------

- Hay que añadir el deploy del servicio (el servlet) en tomcat modificando el siguiente fichero:
C:\soap\jakarta-tomcat-3.2.4\conf\server.xml

Se añade un nodo Context dentro de <ContextManager> (al final del fichero):

...
	<Context path="/quotation"
                 docBase="C:/soap/soapuser-1.0/src/com/soapuser/soap/server/quotation"
                 crossContext="true"
                 debug="0"
                 reloadable="true"
                 trusted="false">
        </Context>

    </ContextManager>
</Server>

- Comprobar la ruta de la BBDD XML en:
soap\soapuser-1.0\src\com\soapuser\soap\server\quotation\web-inf\web.xml

- Para arrancar Tomcat desde Eclipse:
  Open Run Dialogue ...
  Java Application
  Pestaña Main:
    Proyect : SOAP
    Main Class: org.apache.tomcat.startup.Tomcat
  Pestaña Arguments:
     -Dtomcat.home="C:\soap\jakarta-tomcat-3.2.4"
  Pestaña JRE: 1.4.2
- Arrancarlo desde Eclipse. Debe salir en la consola:
  2001-07-24 01:18:15 - ContextManager: Adding context Ctx( /quotation )

- Lo bueno de esto es que ahora se puede debuggear mazo super bien y guay

POR HACER PARA DEBUGGEAR BIEN:

Note that as the Tomcat server is running within the IDE you can run it in debug mode and put breakpoints in the service code. If you download the source code for SOAP and Tomcat from Apache you can even debug all the way through those levels as well (to do that you will need to add the SOAP and Tomcat source files to your project's source path, remove the corresponding jars from the required librearies and recompile). As a further aid to debugging you can run the TCP/IP Tunnel GUI (as specified in the previous sections) to see the SOAP dialogue as it is happening.


---------------------------------------------------
-- DEPLOY DEL NUEVO SERVICIO CREADO     -----------
---------------------------------------------------

- Ejecutar desde cmd:
   cd C:\soap\tools\soap-2_2
   mydeployer.bat C:\soap\soapuser-1.0\src\com\soapuser\soap\server\quotation\DeploymentDescriptor.xml

- Comprobar que esta el nuevo servicio urn en 
   http://localhost:8080/soap/admin/index.html


---------------------------------------------------
-- PROBAR DESDE ECLIPSE EL CLIENTE JAVA    --------
---------------------------------------------------

PRUEBA UNO:

 Open Run Dialogue
 Java Application (Name: Test WS GetAllQuotions)
 Main Class: com.soapuser.soap.client.quotation.GetAllQuotations
 Program Args: http://localhost:8080/soap/servlet/rpcrouter


PRUEBA DOS:

 Open Run Dialogue
 Java Application (Name: Test WS SubmitQuotation)
 Main Class: com.soapuser.soap.client.quotation.SubmitQuotation 
 Program Args: http://localhost:8080/soap/servlet/rpcrouter "Kennedy, John F." "Forgive your enemies, but never forget their names."


PRUEBA TRES:

 Open Run Dialogue
 Java Application (Name: Test WS GetQuotationsByAuthor)
 Main Class: com.soapuser.soap.client.quotation.GetQuotationsByAuthor
 Program Args: http://localhost:8080/soap/servlet/rpcrouter "Wilde, Oscar"



--> Se supone que los registros se van guardando, pero eso cada 30min. Eso se configura en el web.xml del servicio web.

--> Para debuggear las llamadas, ejecutar el tunnel.bat, y redireccionar las llamadas al puerto 5555


----------------------------------------------------
-- ESCRIBIR UN CLIENTE JAVA ------------------------
----------------------------------------------------


Understanding the Source Files
As a way of explaining how these clients work, here are the instructions for writing a SOAP client using Apache SOAP for Java as delivered in the Apache Documentation itself (instructions in italics), followed by an explanation and/or code snippet from the GetQuotationsByAuthor client to illustrate.

   1. Obtain the interface description of the SOAP service, so that you know what the signatures of the methods that you wish to invoke are.

          // Quotation[] getAllQuotations ( );
          // String[] getQuotationsByAuthor ( String author );
          // void submitQuotation ( String author, String text );

   2. Make sure that there are serializers registered for all parameters which you will be sending, and deserializers for all information which you will be receiving back.

          // Standard java types (such as int or String) are handled 
          // automatically. The complex type Quotation is registered 
          // using the following code 

          SOAPMappingRegistry smr = new SOAPMappingRegistry();
          BeanSerializer beanSer = new BeanSerializer();
          smr.mapTypes(Constants.NS_URI_SOAP_ENC,
                       new QName("urn:QuotationService", "quotation"),
                       Quotation.class, beanSer, beanSer);

   3. Create the org.apache.soap.rpc.RPCMessage.Call object.

          // note that we must also link the SOAPMappingRegistry 
          // object to it and set the encoding style (set here 
          // to the standard SOAP encoding) 

          Call call = new Call();
          call.setSOAPMappingRegistry(smr);
          call.setEncodingStyleURI(Constants.NS_URI_SOAP_ENC);

   4. Set the target URI in the Call object using the setTargetObjectURI(...) method.

          call.setTargetObjectURI("urn:QuotationService");

   5. Set the method name that you wish to invoke in the Call object using the setMethodName(...) method.

          call.setMethodName("getQuotationsByAuthor");

   6. Create any Parameter objects necessary for the RPC call and set them in the Call object using the setParams(...) method.

          // the parameters are set up in a vector - to send more 
          // than one parameter, just keep doing addElement (as can 
          // be seen in the SubmitQuotation client). 

          Vector params = new Vector();
          params.addElement(new Parameter("Author", String.class,
                                          "Wilde, Oscar", null));
          call.setParams(params);

   7. Execute the Call object's invoke(...) method and capture the Response object which is returned from invoke(...). The invoke(...) method takes in two parameters, the first is a URL which identifies the endpoint at which the service resides and the second is the value to be placed into the SOAPAction header (can be empty).

          // note that if we catch a SOAPException that means 
          // we had an error client-side (not server-side) 

          Response resp;
          try
          {
              resp = call.invoke(
                "http://localhost:8080/soap/servlet/rpcrouter", "");
          }
          catch (SOAPException e)
          {
              System.err.println("Caught SOAPException (" +
                e.getFaultCode() + "): " + e.getMessage());
              return;
          }

   8. Check the Response object to see if a fault was generated using the generatedFault() method.

          if (!resp.generatedFault())

   9. If a fault was returned, retrieve it using the getFault(...) method, otherwise extract any result or returned parameters using the getReturnValue() and getParams() methods respectively.

          if (!resp.generatedFault())
          {
              Parameter ret = resp.getReturnValue();
              Object value = ret.getValue();
              if ( value != null )
              {
                  String[] tlist = (String[])value;
                  System.out.println();
                  for ( int i = 0; i < tlist.length; i++ )
                      System.out.println(tlist[i]);
              }
          }
          else
          {
              Fault fault = resp.getFault();
              System.err.println("Generated fault: ");
              System.out.println ("  Fault Code   = "
          	                    + fault.getFaultCode());
              System.out.println ("  Fault String = "
          	                    + fault.getFaultString());
          }
