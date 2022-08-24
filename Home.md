# Bienvenido a Facturama dotnet SDK


## 1-Registrate en Facturama.

>La API se maneja en 2 entornos independientes (Sandbox y Producción), dependiendo del entorno que deseas usar, requieres una cuenta del mismo.
>
>Crear una cuenta en ambiente de pruebas (SandBox), [https://dev.facturama.mx/api/registro](https://dev.facturama.mx/api/registro)
>
>Crear una cuenta en ambiente Producción, [https://app.facturama.mx/api/registro](https://app.facturama.mx/api/registro)

## URL para las peticiones

>Sandbox / Pruebas: https://apisandbox.facturama.mx/
>
>Productivo / Facturas reales: https://api.facturama.mx/
>
>1. Que tu usuario de Sandbox sea diferente del de Producción emplea diferentes usuarios y contraseñas para los distintos ambientes esto te evitará >confusiones respecto al ambiente con el que estas trabajando.
>
>2. Que los datos empleados para hacer las pruebas sean un poco diferentes o completamente diferentes a los reales de tu negocio En el ambiente Sandbox >no coloques los datos precisos de tu empresa o negocio esto te evitará confusiones respecto al ambiente con el que estas trabajando, y te permitirá >identificar un comprobante de pruebas con respecto a uno real, con tan solo ver el XML o PDF.
>


## 2-Generar Token de autenticación

>Para realizar cualquier llamada a nuestra api deberá generar su token de autentificación basic a partir de su usuario y contraseña
>
><credenciales>
>
>Las credenciales son construidas de esta forma:
>
>El usuario y la contraseña se combinan con dos puntos (pruebas:pruebas2011).
>
>El string resultante está basado en la codificación base64 (cHJ1ZWJhczpwcnVlYmFzMjAxMQ==).

```bash
"Authorization: cHJ1ZWJhczpwcnVlYmFzMjAxMQ=="''
```

## 3- Carga tus catálogos

### Producto

>[Ejemplos](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#productos)

### Cliente

>[Ejemplos](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#clientes)

### Sucursal

>[Ejemplos](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#lugar-de-expedici%C3%B3n)

## 4- Crear CFDI 3.3

>[Ejemplo CFDI 3.3](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#cfdi-33-1)
>
>[Ejemplo CFDI 4.0](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#cfdi-40)
>
## 5- Descargar XML o PDF

>[Ejemplo](https://github.com/Facturama/facturama-dotnet-sdk/wiki/API-Web#descargar-factura)

[Puedes encontrar la documentación completa aquí:](https://apisandbox.facturama.mx/guias)