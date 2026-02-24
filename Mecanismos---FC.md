# Tabla de Contenido

## Especificación Técnica Servicio: "SrvReturnBalanceSettleAccGMF" - "AddReturnBalanceSettleAccGMF"

## Informacion Mensajeria
| No. | Nombre Servicio | Descripción Interfaz | Canal | Proveedor | Nombre Operación | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvReturnBalanceSettleAccGMF | Devolución de Saldo GMF a clientes con cuentas saldadas o por saldar  | SOFIA | Flexcube | AddReturnBalanceSettleAccGMF | accounts |


## Informacion del Legado

| Servicio | FCUBSUPService |
| -------------------------- | -------------------------- |
| Operación | CreateTransaction |
| Entidad | Flexcube1 |
| Plataforma | IIB |
| Protocolo | JMS |
| Formato | XML |
| Modelo Consumo | Request/Reply Síncrono |

## Contexto de exposicion Backend

| Contexto                | N/A |
| ----------------------- | ------------------------------------------- |
| Seguridad               | N/A |
| Nombre MPG/WSP          | N/A
|  Internal/External      | N/A |
| Contrato (WSDL/Swagger) | N/A |

## Mapeos

## Definicion Tecnica Mapeos				
| Servicio                  | FCUBSUPService |
| ------------------------- | ------------------- |
| Operación                 | CreateTransaction |
| Plataforma Origen         | ESB |
| Plataforma Destino        | Flexcube |
| Protocolo                 | JMS |
| Formato                   | XML |

## Mensaje Solicitud

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Solicitud</th>
    </tr>
    <tr>
      <th colspan="4">Campo Origen<br>ESB</th>
      <th colspan="10">Campo Destino<br>Flexcube</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/MSGID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador de la transaccion</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>XZ0002145590</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Se debe realizar homologación</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CNL</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/BRANCH</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Oficina</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>112</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE_USERID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificación</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>PEDRO1</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/UBSCOMP</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SERVICE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBSUPService</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/OPERATION</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CreateTransaction</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE_OPERATION</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CreateTransaction</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/USERID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CHNLUSER1</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[1]/NAME</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CUTOFFSTAT</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[1]/VALUE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de banco.</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>1</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[2]/NAME</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>SSUPERVISION</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[2]/VALUE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Id Supervisión.</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>1</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[3]/NAME</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>TERMINAL</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[3]/VALUE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>IP de donde se consume el servicio</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>T93493/B</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[4]/NAME</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>XREF</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM[4]/VALUE</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador de la transaccion</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>1</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:AccountNumber</td>
      <td>String</td>
      <td>1</td>
      <td>4</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/TXNACC</td>
      <td>String</td>
      <td>1</td>
      <td>4</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de cuenta</td>
      <td>N/A</td>
      <td>accountNumber</td>
      <td>50048245698</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:Concept</td>
      <td>String</td>
      <td>1</td>
      <td>16</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/PRD</td>
      <td>String</td>
      <td>1</td>
      <td>16</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Producto de flexcube se debe enviar el producto parametrizado para la operación AX403 y las diversas causales.  Se debe tener tabla homologacion ISPEC CAUSAL y PRODUCTO FLEXCUBE</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>A</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:Amt</td>
      <td>String</td>
      <td>1</td>
      <td>20</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/TXNAMT</td>
      <td>String</td>
      <td>1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Monto de la transacción</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>10000</td>
    </tr>
	<tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/TXNCCY</td>
      <td>String</td>
      <td>1</td>
      <td>35</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Moneda</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>COP</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID</td>
      <td>String</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/XREF</td>
      <td>String</td>
      <td>1</td>
      <td>3</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero Referencia de la transacción para el sistema externo</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>XZ0002145590</td>
    </tr>
	<tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:ProductId/ifx:BranchId</td>
      <td>String</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Transaction-Details/TXNBRN</td>
      <td>String</td>
      <td>1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Oficina de la cuenta principal de la transacción</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>40</td>
    </tr>
  </tbody>
</table>


## Mensaje Respuesta
### Mensaje Respuesta Exitosa

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Respuesta Exitoso</th>
    </tr>
    <tr>
      <th colspan="4">Campo Destino<br>Flexcube</th>
      <th colspan="10">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Codigo\_Respuesta\_IFX Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>0</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_HEADER/MSGSTAT</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Severidad\_error.
	  Se homologa el valor del campo origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>SUCCESS</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Mensaje respuesta
	  Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_WARNING_RESP/WARNING[n]/WCODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo\_Respuesta\_HOST                                          
	  Se mapea únicamente la parte numérica del código de la respuesta</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>0</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_WARNING_RESP/WARNING[n]/WDESC</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje\_Respuesta\_HOST                                      
	  Se concatenan el código y la descripción entregados por FC separados por “::”</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/Transaction-Details/LCYTOTCHGAMT</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:CommisionValue</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Cuenta abono</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>10000</td>
    </tr>
  </tbody>
</table>

### Mensaje Respuesta Error

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Respuesta Error</th>
    </tr>
    <tr>
      <th colspan="4">Campo Destino<br>Backend</th>
      <th colspan="10">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo\_Respuesta\_IFX Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>100</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_HEADER/MSGSTAT</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Severidad\_error.
	  Se homologa el valor del campo origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FAILURE</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje respuesta
	  Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>No es posible procesar la transaccion- Comuniquese con la entidad</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo\_Respuesta\_HOST                                          
	  Se mapea únicamente la parte numérica del código de la respuesta</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>100</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_ERROR_RESP/ERROR[1]/EDESC</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:addRtnBcSettleAccGMFResponse/v1:RtnBcSettleAccGMFRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje\_Respuesta\_HOST                                      
	  Se concatenan el código y la descripción entregados por FC separados por “::”</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
  </tbody>
</table>

##Homologaciones
			
| Nombre de la BD:          | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: |  ESB_HOMOLOGATION |
| Si se guarda en cache indicar su nombre: | HOMOLOGATIONS |
| Indicar Atributo (NOM_ATTRIBUTE): | Canal|
| Campo a homologar:        | Channel |

| Nombre de la BD:          | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: |  ESB_PRODUCT |
| Si se guarda en cache indicar su nombre: | HOMOLOGATIONS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A|
| Campo a homologar:        | Concept |