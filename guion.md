# Tabla de Contenido

- [Descripción de Entrega o Cambio](#descripción-de-entrega-o-cambio)
  - [Glosario](#glosario)
  - [Prerrequisitos](#prerrequisitos)
  - [Configuración de Objetos MQ](#configuración-de-objetos-mq)
  - [Configuración Base de Datos](#configuración-base-de-datos)
  - [Despliegue de Componente de Configuración en WSRR](#despliegue-de-componente-de-configuración-en-wsrr)
  - [Despliegue de los Componentes de la Solución](#despliegue-de-los-componentes-de-la-solución)
  - [Configuración Consumo de Servicios REST](#configuración-consumo-de-servicios-rest)
- [Descripción de Entrega o Cambio](#descripción-de-entrega-o-cambio)  
  - [Restauración de los Componentes de la Solución](#restauración-de-los-componentes-de-la-solución)
  - [Restauración de Objetos MQ](#restauración-de-objetos-mq)
  - [Restauración Base de Datos](#restauración-base-de-datos)
  - [Restauración de Componente de Configuración en WSRR](#restauración-de-componente-de-configuración-en-wsrr)

## Descripción de Entrega o Cambio

### Guion de montaje para el paso entre ambientes del Banco Popular para el requerimiento que corresponde al servicio de SrvReturnBalanceSettleAccGMF, Devolución de saldo GMF a clientes con cuentas saldadas o por saldar .



## Glosario

NOTA: Para la correcta ejecución de los comandos que hacen parte del guión de montaje y sus anexos, se debe realizar el reemplazo de las siguientes palabras clave con el valor adecuado para cada ambiente:

BROKERNAME: Reemplazar por el nombre de la instancia de IBM Integration Bus creada para el ambiente donde se ejecutarán los comandos.

GRUPOEJECUCION: Reemplazar por el nombre del grupo de ejecución donde se desplegaran las aplicaciones.

WSRRURL: Reemplazar por la URL del ambiente de WSRR donde se realizará el despliegue.

WSRRUSER: Reemplazar por nombre de usuario usado para conectarse a WSRR.

QMNAME: Reemplazar por el nombre el Queue Manager creada para el ambiente donde se ejecutarán los comandos.

DBUSER: Reemplazar por el nombre de usuario usado para conectarse a la base de datos.

FOLDERPATH: Reemplazar por la ruta base donde reposa la documentación, scripts y fuentes ubicada en el directorio de SVN: 

Documentación:

[int-iib-srv-SrvReturnBalanceSettleAccGMF-middleware-esql.wiki](https://github.com/BancoPopular/int-iib-srv-SrvReturnBalanceSettleAccGMF-middleware-esql/wiki)

Fuentes:

[int-iib-srv-SrvReturnBalanceSettleAccGMF-middleware-esql](https://github.com/BancoPopular/int-iib-srv-SrvReturnBalanceSettleAccGMF-middleware-esql)


## Prerrequisitos

Para el montaje de los servicios de SrvReturnBalanceSettleAccGMF que cubren los escenarios descritos en el numeral 2. Descripción de entrega o cambio, es necesario tener desplegados previamente los componentes comunes descritos a continuación:

|Componente|Descripción|Ruta del Guion de instalación|Servidor de Integración en el cual desplegar|
| :-: | :-: | :-: | :-: |
|<p>GlobalCacheJava</p><p>GlobalCache</p>|Librerías comunes de la nueva arquitectura| svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTO_CORE/FABRICA/ASSIST/Commons_IBUS10/GlobalCache||
|Commons |Librerías comunes de la nueva arquitectura| svn://10.200.156.33/REPOSITORIO_SISTEMAS_INTEGRACION/BUS/PROYECTO_CORE/FABRICA/ASSIST/Commons_IBUS10/Commons||

- Cada archivo .bar generado se debe configurar con 25 instancias adicionales.
- Para realizar la instalación se debe validar que el directorio donde se requieran colocar los archivos ejecutables, tenga permisos de ejecución del usuario mqsi.
- El componente se debe desplegar en el grupo de ejecución: 


## Configuración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (p.e: WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: 

MQ-SrvReturnBalanceSettleAccGMF.mq y Verify\_MQ-SrvReturnBalanceSettleAccGMF.mq que se encuentran en el directorio /FOLDERPATH/MQ.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/MQ-SrvReturnBalanceSettleAccGMF.mq |tee MQ-SrvReturnBalanceSettleAccGMF.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvReturnBalanceSettleAccGMF.mq |tee MQ\_Verify-SrvReturnBalanceSettleAccGMF.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos MQ-SrvReturnBalanceSettleAccGMF.log y MQ\_Verify-SrvReturnBalanceSettleAccGMF.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Configuración Base de Datos

Para la creación de registros de Homologación que requieren los servicios, se debe ingresar a la base de datos AUDITORIA y realizar la ejecución con base en el contenido del script de Homologación BD\_SrvReturnBalanceSettleAccGMF.sql  y Verify\_BD\_SrvReturnBalanceSettleAccGMF

Este script de encuentra en la ruta /FOLDERPATH /DB.  Posteriormente, verificar la inserción de registros en la base de datos.

Colocar respectiva información de acuerdo con la solicitud de Base de datos.

|Ambiente|SID|Esquema|IP|Puerto|
| :- | :- | :- | :- | :- |
|QA|BUSQA19|AUDITORIA|10\.200.154.69|1522|
|Producción|<p>IIB10PRD1</p><p>IIB10PRD2</p>|` `AUDITORIA|<p>10\.212.12.5 Nodo 1</p><p>10\.212.12.6 Nodo 2</p><p>BUSBDPROD-SCAN </p><p>(Servicio RAC DB </p><p>10\.212.12.9 </p><p>10\.212.12.12</p><p>10\.212.12.13)</p>|` `1532|

## Despliegue de Componente de Configuración en WSRR

N/A

## Despliegue de los Componentes de la Solución

(configuración bar en propiedades que lo requiera)

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar el archivo de despliegue SrvReturnBalanceSettleAccGMF.bar que se encuentran en el directorio /FOLDERPATH/BAR.

Utilizando la consolaSSH (Putty)  asignar permisos (775) sobre cada archivo de despliegue en el servidor.

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy BROKERNAME -e GRUPOEJECUCION -a /FOLDERPATH/SrvReturnBalanceSettleAccGMF.bar -w 200 | tee BAR\_SrvReturnBalanceSettleAccGMF.log

Descargar los archivos BAR\_SrvReturnBalanceSettleAccGMF.log y que se generan como soporte de evidencias.

## Configuración Consumo de Servicios REST

La activación del consumo de servicios REST en el Broker viene deshabilitada por defecto, es decir, si se despliega una aplicación REST en un servidor de integración que no tenga cierta configuración previa, esta toma otros puertos diferentes a los que tiene asignados para los nodos SOAP HTTPS. En este orden, será necesario ejecutar los siguientes comandos para que el servicio REST desplegado en cierto servidor de integración tome los mismos puertos utilizados por peticiones SOAP HTTPS. A continuación, los comandos que se deben ejecutar para que la activación del consumo de servicios REST quede habilitada:

mqsichangeproperties BROKERNAME -e GRUPOEJECUCION -o ExecutionGroup -n httpNodesUseEmbeddedListener -v true

mqsichangeproperties BROKERNAME -e GRUPOEJECUCION -o HTTPSConnector -n corsEnabled -v true

# DESCRIPCIÓN DEL PROCEDIMIENTO DE REVERSO

## Restauración de los Componentes de la Solución

Utilizando la consola SSH (Putty) ejecutar los siguientes comandos como usuario mqsi: 

mqsideploy BROKERNAME  -e  GRUPOEJECUCION -d SrvReturnBalanceSettleAccGMF.bar -w 200 | tee BAR\_REVERSE\_SrvReturnBalanceSettleAccGMF.log

Descargar los archivos BAR\_REVERSE\_SrvReturnBalanceSettleAccGMF.log que se generan como soporte de evidencia.

## Restauración de Objetos MQ

Utilizando una herramienta de transferencia de archivos remota (Ej, WinSCP) conectarse al servidor de IIB con el usuario mqsi y copiar los scripts de configuración de objetos MQ: Reverse\_MQ-SrvReturnBalanceSettleAccGMF.mq y Verify\_MQ-SrvReturnBalanceSettleAccGMF.mq que se encuentran en el directorio /FOLDERPATH/MQ.

1. Utilizando la consolaSSH (Putty) asignar permisos (775) sobre los scripts en el servidor.
1. Utilizando la consolaSSH (Putty) ejecutar los siguientes comandos como usuario mqsi:

runmqsc QMNAME  < /FOLDERPATH/Reverse\_SrvReturnBalanceSettleAccGMF.mq |tee Reverse\_MQ-SrvReturnBalanceSettleAccGMF.log

runmqsc QMNAME  < /FOLDERPATH/Verify\_MQ-SrvReturnBalanceSettleAccGMF.mq |tee MQ\_Verify\_Reverse\_SrvReturnBalanceSettleAccGMF.log

1. Verificar que los dos scripts no generen errores.
1. Descargar los archivos Reverse\_MQ-SrvReturnBalanceSettleAccGMF.log y MQ\_Verify\_SrvReturnBalanceSettleAccGMF.log que se generan en el punto 2 como soporte de evidencias del despliegue.

## Restauración Base de Datos

Para el reverso de la creación de registros de Homologación que requieren los servicios, se debe ingresar a la base de datos AUDITORIA y realizar la ejecución con base en el contenido del script de Homologación Reverse\_BD\_SrvReturnBalanceSettleAccGMF.sql

Este script de encuentra en la ruta  /FOLDERPATH/DB.  Posteriormente, verificar la inserción de registros en la base de datos.

## Restauración de Componente de Configuración en WSRR

N/A