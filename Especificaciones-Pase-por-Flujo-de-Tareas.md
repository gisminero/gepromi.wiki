**Nombre:** Seguimiento de Flujo de Tareas GeProMi

**Descripcion:**
       
       Recordar otorgar permisos si necesitamos que el usuario ingrese Documentos en el Flujo.
       En el caso que el trámite se encuentre con flujo construido, se seguirá por el flujo de tareas.

       Ultima versión 07-08-2019 - Solucionado el problema al ingresar documentos en el flujo
  

**Autor:** Gis Minero Nacional

**Sitio web:** 

Necesita de los siguientes módulos para funcionar correctamente:

    >> base
    >> gepromi
    >> tarea_flujo
    >> expediente

Debe tener cargada las siguientes vistas:

    'data' : [
        'views / views_over.xml' ,

        'views / views.xml' ,

        'views / views_subproc.xml' ,

        'security / tarea_security.xml' ,

        'security / ir.model.access.csv' ,
    ],

[Volver](https://github.com/gisminero/gepromi/wiki/Pase-de-Expediente)