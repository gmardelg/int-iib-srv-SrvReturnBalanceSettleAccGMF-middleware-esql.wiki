# Tabla de Contenido

## Especificacion Tecnica Servicio: SrvModifyOverdraftLineFlexcube - ModifyOverdraftLine

## Informacion Mensajeria
| No. | Nombre Servicio | Descripcion Interfaz | Canal | Proveedor | Nombre Operacion | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvOverdraftLine_ModifyOverdraftLine| Modificacion de las lineas de sobregiro desde el canal Sofia | Sofia | Flexcube | ModifyOverdraftLine | prodschnsmngt |


## Informacion del Legado

| Servicio | LSFacilityService |
| -------------------------- | -------------------------- |
| Operación | FacilityModify |
| Entidad | Flexcube |
| Plataforma | IIB |
| Protocolo | JMS |
| Formato | XML |
| Modelo Consumo | Asincrono |

## Contexto de exposicion Backend

| Contexto                | N/A  |
| ----------------------- | ------------------------------------------- |
| Seguridad               | N/A  |
| Nombre MPG/WSP          | N/A  |
|  Internal/External      | N/A  |
| Contrato (WSDL/Swagger) | N/A  |

## Mapeos

## Mensaje Solicitud

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Solicitud</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Origen
ESB</th>
    <th colspan='9'>Campo Destino
Flexcube</th>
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
     <th>Descripcion</th>
     <th>Metodo de Ofuscamiento</th>
     <th>Ejemplo</th>
    </tr>
   </thead>
   <tbody>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:RqUID</td>
                    <td>Integer</td>
                    <td>0..1</td>
                    <td>N/A</td>
                    <td>FCUBS_REQ_ENV/FCUBS_HEADER/TXNID</td>
                    <td>String</td>
                    <td>1</td>
                    <td>N/A</td>
                    <td>YYYYMMDD HHMMSS</td>
                    <td>Mapeo</td>
                    <td>ID de la transaccion enviado por el Canal</td>
                    <td></td>
                    <td>1756916925396</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:MsgRqHdr/v2:Channel</td>
           <td>Integer</td>
                    <td>1</td>
                    <td>N/A</td>
           <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE</td>
           <td>String</td>
           <td>0..1</td>
           <td>N/A</td>
           <td>YYYYMMDD HHMMSS</td>
           <td>Homologacion</td>
           <td>CANAL</td>
           <td></td>
           <td>CNL</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
                    <td>Integer</td>
                    <td>1</td>
                    <td>N/A</td>
                    <td>FCUBS_REQ_ENV/FCUBS_HEADER/BRANCH</td>
                    <td>String</td>
                    <td>0..1</td>
                    <td>N/A</td>
                    <td>YYYYMMDD HHMMSS</td>
                    <td>Mapeo</td>
                    <td>Codigo de la oficina</td>
                    <td></td>
                    <td>085</td>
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
                    <td>Constante</td>
                    <td></td>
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
                    <td>Nombre del servicio de FC</td>
                    <td></td>
                    <td>LSFacilityService</td>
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
                    <td>Nombre de la operacion de FC</td>
                    <td></td>
                    <td>FacilityModify</td>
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
                    <td>Constante de usuario</td>
                    <td></td>
                    <td>CHNLUSER1</td>
    </tr> 
    <tr>
                    <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
                    <td>Integer</td>
                    <td>0..1</td>
                    <td>N/A</td>
                    <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE_USERID</td>
                    <td>String</td>
                    <td>1</td>
                    <td>N/A</td>
                    <td>N/A</td>
                    <td>Mapeo</td>
                    <td>Numero de documento del operador que consume el servicio</td>
                    <td></td>
                    <td>1023920634</td>
    </tr>   
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:ChkNum</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/LIABNO</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
                    <td>N/A</td>
                    <td>Mapeo</td>
     <td>Limite Global</td>
     <td></td>
     <td>000227510</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/v2:Code</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/LINECODE</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
                    <td>N/A</td>
                    <td>Mapeo</td>
     <td>Codigo de Linea de Sobregiro</td>
     <td></td>
     <td>000227510</td>
    </tr>
                <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:CurCode</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/LINESERIAL</td>
     <td>String</td>
     <td>0..1</td>
     <td>N/A</td>
                    <td>N/A</td>
     <td>Mapeo</td>
     <td>Codigo de Serie de Linena de Sobregiro</td>
     <td></td>
     <td>000049992</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
     <td>String</td>
     <td>1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/UNIQUEIDTYPE</td>
     <td>String</td>
     <td>1</td>
     <td>N/A</td>
                    <td>N/A</td>
     <td>Mapeo</td>
     <td>Tipo identificacion cliente</td>
     <td></td>
     <td>1</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
     <td>String</td>
     <td>1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/UNIQUEIDNUMBER</td>
     <td>String</td>
     <td>1</td>
     <td>N/A</td>
                    <td>N/A</td>
     <td>Mapeo</td>
     <td>Identificacion cliente</td>
     <td></td>
     <td>485141526</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:MaxAmt</td>
     <td>Decimal</td>
     <td>0..1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/LIMITAMOUNT</td>
     <td>Decimal</td>
     <td>0..1</td>
     <td>N/A</td>
                    <td>N/A</td>
     <td>Mapeo</td>
     <td>Monto Limite del Cupo de Sobregiro</td>
     <td></td>
     <td>2500000</td>
    </tr>
    <tr>
     <td>v1:ModifyOverdraftLineRequest/v1:ModifyOverdraftLineRq/ifx:Amt</td>
     <td>Decimal</td>
     <td>0..1</td>
     <td>N/A</td>
     <td>FCUBS_REQ_ENV/FCUBS_BODY/Facility-Full/APPROVEDAMT</td>
     <td>Decimal</td>
     <td>0..1</td>
     <td>N/A</td>
                    <td>N/A</td>
     <td>Mapeo</td>
     <td>Monto de Cupo de Sobregiro Aprobado</td>
     <td></td>
     <td>2500000</td>
    </tr>
   </tbody>
  </table> 

## Mensaje Respuesta

### Mensaje Respuesta Exitosa

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Respuesta Exitoso</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Destino
Backend</th>
   <th colspan='9'>Campo Origen
ESB</th>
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
   <th>Descripcion</th>
   <th>Metodo de Ofuscamiento</th>
   <th>Ejemplo</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:StatusCode</td>
   <td>Long</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Codigo de Respuesta exitosa</td>
   <td></td>
   <td>0</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:Severity</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Codigo IFX</td>
   <td></td>
   <td>Info</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:StatusDesc</td> 
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Constante</td>
   <td>Estado de la transaccion</td>
   <td></td>
   <td>Transaccion Exitosa</td>
  </tr>
 </tbody>
</table>

### Mensaje Respuesta Error

<table border='1' cellspacing='0' cellpadding='5'>
 <thead>
  <tr>
   <th colspan='14'>Mensaje Respuesta Erronea</th>
  </tr>
  <tr>
   <th colspan='4'>Campo Destino
Backend</th>
   <th colspan='9'>Campo Origen
ESB</th>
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
   <th>Descripcion</th>
   <th>Metodo de Ofuscamiento</th>
   <th>Ejemplo</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:StatusCode</td>
   <td>Long</td>
   <td>1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Codigo de Respuesta de error</td>
   <td></td>
   <td>100</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:Severity</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Codigo IFX</td>
   <td></td>
   <td>Error</td>
  </tr>
  <tr>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:StatusDesc</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Estado de la transaccion</td>
   <td></td>
   <td>No es posible procesar la transaccion. Comuniquese con la Entidad.</td>
  </tr>
  <tr>
   <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
   <td>Long</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusCode</td>
   <td>Long</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>yyyy-MM-ddTHH:mm:ss.SSSS</td>
   <td>Mapeo</td>
   <td>Toma los dos ultimos digitos del codigo de error de flexcube</td>
   <td></td>
   <td>11</td>
  </tr>
  <tr>
   <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE || FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/EDESC</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>v1:ModifyOverdraftLineResponse/v1:ModifyOverdraftLineRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusDescError</td>
   <td>String</td>
   <td>0..1</td>
   <td>N/A</td>
   <td>N/A</td>
   <td>Mapeo</td>
   <td>Descripcion del error generado por el sistema backend</td>
   <td></td>
   <td>IV-INVALID:: Limit Line no valido</td>
  </tr>
 </tbody>
</table>

## Homologaciones
| Nombre de la BD: | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | ESB_HOMOLOGATION |
| Si se guarda en cache indicar su nombre: | HOMOLOGATIONS |
| Indicar Atributo (NOM_ATTRIBUTE): | Canal |
| Campo a homologar: | SOURCE |

| Nombre de la BD: | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | ESB_DATAIL_ERROR y ESB_ERROR |
| Si se guarda en cache indicar su nombre: | ERRORS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar: | StatusCode, Severity, StatusDesc |