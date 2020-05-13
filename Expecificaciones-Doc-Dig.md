**Nombre:** GeProMi Documentacion Digital

**Resumen:** 
        La Documentación Digital será soporte para el Expediente Digital.
       
**Descripción:**

        Este archivo tiene la función de brindar soporte para el expediente digital.
        Se destacan las siguientes funciones:
        * Soporte para documento adjunto, el cual debe mostrar de alguna manera en el cuerpo del expediente.
        * Soporte para agregar archivo al documento adjunto. Para lo cual se deberán poder unir archivos PDF, sean 
       firmados digitalmente o no.
 
**Autor:** Gis Minero Nacional

**Sitio web:**

Necesita de los siguientes módulos para funcionar correctamente:

    >> base

    >> gepromi

    >> expediente

    >> hr

    >> tarea_flujo_exp 

Contiene las siguientes vistas en xml:

    'data' : [
        'views / views_over.xml' ,
        'views / views.xml' ,
        'security / doc_digital.xml' ,
        'security / ir.model.access.csv' ,
    ]

[Volver](https://github.com/gisminero/gepromi/wiki/doc_digital)