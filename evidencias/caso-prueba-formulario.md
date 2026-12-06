# Casos de prueba del formulario

## Caso 1. Datos correctos

-Correo: silvia@gmail.com
-Teléfono: +34 666 777 888
-Fecha de nacimiento: 27-05-1990
-Contraseña: ponencia360
-Resultado esperado: el navegador permite enviar el formulario.
-Resultado real: aceptado.
-Estado: correcto.

## Caso 2. Correo vacío

-Correo: vacío
-Resultado esperado: el navegador indica que el campo es obligatorio.
-Resultado real: el formulario no se envía y aparece un aviso.
-Estado: correcto.

## Caso 3. Correo con formato incorrecto

-Correo: silvia
-Resultado esperado: el navegador solicita una dirección de correo válida.
-Resultado real: el formulario no se envía y aparece un aviso.
-Estado: correcto.

## Caso 4. Teléfono incorrecto

-Teléfono: 666777888
-Resultado esperado: el navegador solicita el formato +34 666 777 888.
-Resultado real: el formulario no se envía y aparece un aviso.
-Estado: correcto.

## Caso 5. Usuario menor de edad

-Fecha de nacimiento: 15-05-2010
-Resultado esperado: el navegador rechaza una fecha posterior al 23 de noviembre de 2008.
-Resultado real: el formulario no se envía y aparece un aviso.
-Estado: correcto.

## Caso 6. Contraseña demasiado corta

-Contraseña: 1234
-Resultado esperado: el navegador exige un mínimo de ocho caracteres.
-Resultado real: el formulario no se envía y aparece un aviso.
-Estado: correcto.