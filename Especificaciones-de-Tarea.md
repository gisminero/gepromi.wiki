'nombre' : "GeProMi Tareas" ,
    'resumen' : "" "
        Describa cada tarea del flujo de tareas,
        perteneciente a los Procedimientos Mineros.
        Incorpora utilidades para la creación de un flujo de
        de tareas para cada procedimiento minero. "" " ,

    'descripción' : "" "
        Tareas pertencientes a los procedimientos Mineros
    "" " ,

    «autor» : "SIG Minero Nacional" ,
    'sitio web' : "http://www.gismineronacional.com" ,

    # Las categorías se pueden usar para filtrar módulos en la lista de módulos
    # Verifique https://github.com/odoo/odoo/blob/master/odoo/addons/base/module/module_data.xml
    # para la lista completa
    'category' : 'Sin clasificar ' ,
    'version' : '0.1' ,

    # cualquier módulo necesario para que este funcione correctamente
    'depende' : [ 'hr' , 'gepromi' , 'procedimiento' , 'estado_legal' ],