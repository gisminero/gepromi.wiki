'nombre' : "GeProMi Plantillas" ,

    'resumen' : "" "
        Es posible adjuntar plantillas en las tareas con figuras, que luego
        estaran disponibles en la pantalla Expediente.
        "" " ,

    'descripción' : "" "
        Está pensado que las plantillas se encuentran disponibles en un pop up
        que se abre desde un enlace cerca del campo Ubicacion actual
    "" " ,

    «autor» : "Gis Minero Nacional" ,
    'sitio web' : "http://www.gismineronacional.com" ,

    # Las categorías se pueden usar para filtrar módulos en la lista de módulos
    # Verifique https://github.com/odoo/odoo/blob/master/odoo/addons/base/module/module_data.xml
    # para la lista completa
    'category' : 'Sin categorizar' ,
    'version' : '0.3' ,

    # cualquier módulo necesario para que este funcione correctamente
    'depende' : [ 'base' , 'gepromi' , 'tarea' , 'procedimiento' , 'expediente' ],