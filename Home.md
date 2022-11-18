# Indice

## Registros modbus para modula
1. Holding registers
2. Input register
3. discrete input
4. coil - CALL

### Holding registers
La librería cuenta con 3 registros de este tipo, en estos registros se almacenara la información necesaria para realizar un pedido hacia el modula. Sin embargo el pedido no se realizara hasta que el registro de tipo coil tenga el valor de 1.
El primer registro almacena la función que hará el modula, existen 4 funciones, realizar un pedido para sacar material, realizar un pedido para almacenar material, pedir el estatus o información de la bandeja, y devolver la bandeja a almacenamiento. 

- 1 = entrada de material
- 2 = salida de material
- 3 = estatus de la bandeja
- 4 = devolver bandeja al almacén

El segundo registro indica el codigo del producto, para este caso solo existe 1 producto, el cual tiene el nombre de fixture, esre es representado por el valor de 1.

El tercer registro indica la cantidad de unidades de material, en este caso solo es nesesaria para la funcion de salida de material y entrada de material, para las demas funciones no es nesesaria.

Un ejemplo para pedir 1 fixture del modula seria el siguiente:

```python
from pyModbusTCP.client import ModbusClient
myhost = #direccion ip
myport = #puerto
server = ModbusClient(host=myhost,port=myport)


server.write_multiple_registers(0,[2,1,1])
```

### Input registers
Existen 5 registros de este tipo, estos registros solo se actualizaran cuando se haya usado la funcion 3 del modula, la cual es solicitar el estatus de la bandeja. El primer registro representa el estatus de la bandeja, este puede tomar dos valores 1 y 2, cuando la bandeja este en el estado de 1 los demas registros no se actualizaran, solo se actualizaran cuando este en el estado 2, que es cuando la bandeja ya estara lista

- 1 = not in picking, o la bandeja esta en camino para ser usada
- 2 = in picking, o la bandeja ya esta lista para que los productos sean recogidos

El segundo registro representa la posicion en X donde este el producto

El tercer registro representa la posicion en y del producto

El cuarto regustrio representa el ancho del producto

El quinto regiustro representa la altura del producto

### discrete input
Solo se tiene un registro de este tipo, este registro tomara el valor de 1 cuando una persona este usando o escribiendo algun registro en el modula, esto para que otros usuarios puedan visualizar que el modula este en uso y no intenten usar al mismo tiempo

### coil - CALL
Este registro es la confirmacion de la funcion o el pedido, mientras este registro este en 0 se podra modificar los holding register sin que el modula se mueva, una vez que este registro tome el valor de 1 el modula ejecutara la accion que se este indicando en el primer holding register, para devolver la bandeja de manera que la accion sea realizada por el modula sera la siguiente:


```python
from pyModbusTCP.client import ModbusClient
myhost = #direccion ip
myport = #puerto
server = ModbusClient(host=myhost,port=myport)


server.write_multiple_registers(0,[2,1,1])
server.write_multiple_coil([0,[1]])

server.write_multiple_registers(0,[5])
```
