### Agregar Producto
| Campo| Información|
| -----| ---- |
| Autor | Edwin Palacios 27/09/2022 |
| Nombre | Agregar Producto |
| Descripción | Agrega un producto con los siguientes datos código, nombre y cantidad) |
| Datos entrada| Código, nombre y cantidad |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos del producto |  |
| 2. Dar click en botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar codigo no sea 0|
| | 5. Validar que el nombre no sea null|
| | 6. Validar cantidad no sea 0
## Excepciones

| Paso | Solución|
| -----| ---- |
| | verifica que los campos estan diligenciados|
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de inicio|