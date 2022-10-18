### Agregar Producto
| Campo| Información|
| -----| ---- |
| Autor | Edwin Palacios 27/09/2022 |
| Nombre | Editar Producto |
| Descripción | editar un producto previamente creado y los datos que se pueden modificar son los siguientes datos nombre y cantidad) |
| Datos entrada| nombre y cantidad |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | tener un producto creado|
| Postcondiciones | N/A |
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Editar los datos del producto |  |
| 2. Dar click en botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar codigo no sea 0|
| | 5. Validar que el nombre no sea null|
| | 6. Validar cantidad no sea 0
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno por campo vacio |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de inicio|