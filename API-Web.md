# Operaciones Generales del CFDI

## Clientes
```cs
 var cliente = facturama.Clients.Create(new Client
                {
                    Id = "",
                    Email = "ejemplo@ejemplo.com.mx",
                    EmailOp1 = "ejemplo2@ejemplo.com.mx",
                    EmailOp2 = "ejemplo3@ejemplo.com.mx",
                    Rfc = "CACX7605101P8",
                    Name = "XOCHILT CASAS CHAVEZ",
                    TaxResidence = null,
                    NumRegIdTrib = null,
                    FiscalRegime="605",
                    TaxZipCode = "10740",
                    CfdiUse = "G03",
                    Address = new Address
                    {
                        Street = "Calle de pruebas",
                        ExteriorNumber = "123",
                        InteriorNumber = "B",
                        Neighborhood = "Santa Teresa",
                        ZipCode = "10740",
                        Locality = "Ciudad de México",
                        Municipality = "La Magdalena Contreras",
                        State = "Distrito Federal",
                        Country = "Mex",
                    }

                });
```


## Productos

```cs
Product product = new Product()
                {
                    Unit = "Servicio",
                    UnitCode = "E48",
                    IdentificationNumber = "WEB003",
                    Name = "Sitio Web CMS",
                    Description = "Desarrollo de Sitio informativo, de una paginas",
                    //Category="",
                    Price = 6500.0000M,
                    CodeProdServ = "43232408",
                    // NameCodeProdServ= "Software de desarrollo de plataformas web",
                    CuentaPredial = "123456",
                    Taxes = new[]
                   {
                       new Tax
                       {
                           Name="IVA",
                           Rate=0.16m,
                           IsRetention=false,
                       },
                       new Tax
                       {
                           Name="ISR",
                           Rate=0.1m,
                           IsRetention=false,
                       },
                       new Tax
                       {
                           Name="IVA",
                           Rate=0.106667m,
                           IsRetention=true,
                       }
                   }

                };
                product = facturama.Products.Create(product);
```

## Lugar de Expedición

``` cs
var branchoffice = new BranchOffice
            {
                Name="Nueva Sucursal",
                Description="Descripcion de la sucursal",
                Address = new Address
                {
                    Street = "Av. del Sauce",
                    ExteriorNumber = "120",
                    InteriorNumber = "",
                    Neighborhood = "Las Flores",
                    ZipCode = "78116",
                    Locality = "",
                    Municipality = "San Luis Potosi",
                    State = "San Luis Potosi",
                    Country = "México"
                }

            };
            branchoffice= facturama.BranchOffices.Create(branchoffice);
```

## CFDI 3.3
### Tipo Ingreso

## CFDI 3.3

```cs
var cfdi = new Cfdi
{
    Serie = "R",
    Currency = "MXN",
    ExpeditionPlace = "78116",
    PaymentConditions = "CREDITO A SIETE DIAS",
    CfdiType = CfdiType.Ingreso,
    PaymentForm = "03",
    PaymentMethod = "PUE",
    Receiver = new Receiver
    {
        Rfc = "RSS2202108U5",
        Name = "RADIAL SOFTWARE SOLUTIONS",
        CfdiUse = "P01"
    },
    Items = new List<Item>
    {
        new Item
        {
            ProductCode = "10101504",
            IdentificationNumber = "EDL",
            Description = "Estudios de viabilidad",
            Unit = "NO APLICA",
            UnitCode = "MTS",
            UnitPrice = 50.00m,
            Quantity = 2.00m,
            Subtotal = 100.00m,
            Taxes = new List<Tax>
            {
                new Tax
                {

                    Total = 16.00m,
                    Name = "IVA",
                    Base = 100.00m,
                    Rate = 0.160000m,
                    IsRetention = false
                }
            },
            Total = 116.0m
        }
    }
};
var cfdiCreated = facturama.Cfdis.Create(cfdi);
```

### Tipo Egreso
### Tipo Traslado
### Tipo Recepción de pagos
### Tipo Nómina
### Tipo Retenciones e Información de pagos

## CFDI 4.0
### Tipo Ingreso

```cs
var cfdi = new Cfdi
{
    Serie = "R",
    Currency = "MXN",
    ExpeditionPlace = "78116",
    PaymentConditions = "CREDITO A SIETE DIAS",
    CfdiType = CfdiType.Ingreso,
    PaymentForm = "03",
    PaymentMethod = "PUE",
    Receiver = new Receiver
    {
        Rfc = "EKU9003173C9",
        Name = "ESCUELA KEMPER URGATE",
        CfdiUse = "P01",
        FiscalRegime="603",
        TaxZipCode="26015"
    },
    Items = new List<Item>
    {
        new Item
        {
            ProductCode = "10101504",
            IdentificationNumber = "EDL",
            Description = "Estudios de viabilidad",
            Unit = "NO APLICA",
            UnitCode = "MTS",
            UnitPrice = 50.00m,
            Quantity = 2.00m,
            Subtotal = 100.00m,
            TaxObject="02", 
            Taxes = new List<Tax>
            {
                new Tax
                {

                    Total = 16.00m,
                    Name = "IVA",
                    Base = 100.00m,
                    Rate = 0.160000m,
                    IsRetention = false
                }
            },
            Total = 116.0m
        }
    }
};
var cfdiCreated = facturama.Cfdis.Create3(cfdi);
```


## Cancelar CFDI

```.cs
facturama.Cfdis.Remove(cfdiCreated.Id);
```

## Cancelar retenciones
## Descargar Factura

Descarga en el formato deseado xml, html ó pdf
```.cs
facturama.Cfdis.SavePdf($"factura.pdf", cfdiCreated.Id);
facturama.Cfdis.SaveXml($"factura.xml", cfdiCreated.Id);
```

## Obtener CFDI con keywork

Consulta tus facturas en cualquier momento mediante una palabra clave ó algun atributo en específico
```.cs
facturama.Cfdis.List("Expresion en Software");
facturama.Cfdis.List(rfc: "ESO1202108R2");
```

## Enviar CFDI por Email
Envia tu CFDI por Email
```.cs
facturama.Cfdis.SendByMail(cfdiCreated.Id, "diego@facturama.com.mx")
```