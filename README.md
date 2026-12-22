[English guide](guide-en.md) · [Español](README.md)

# Zeni Bot · Guía para grupos de WhatsApp

[Abrir Zeni](https://notzeni.com/) · [Ver tutorial](https://notzeni.com/comandos-autorizargrupo) · [Comparar planes](https://notzeni.com/planes)

Zeni Bot permite moderar enlaces, crear stickers y jugar en un grupo de WhatsApp. Es un proyecto independiente que utiliza Baileys, una integración no oficial. Existe riesgo de restricciones de cuenta. Revisa el aviso de privacidad y avisa al grupo antes de activar funciones que procesen mensajes.

## Prueba en un grupo pequeño

1. Entra en [notzeni.com](https://notzeni.com/), pulsa **Acceder** y selecciona el país de tu número. Sigue los pasos de vinculación en WhatsApp. Nunca compartas tu código.
2. Comprueba el nombre y la foto del grupo. Desde la cuenta responsable del bot escribe `/autorizargrupo` en ese chat.
3. Envía `/menu`. Si el menú no aparece, comprueba la sesión y el grupo autorizado.
4. Responde a una foto propia con `/s` y guarda el sticker en favoritos.

## Antes de moderar

El bot necesita permisos de administrador para borrar mensajes o expulsar miembros. Prueba las excepciones de enlaces y comunica las reglas antes de activar expulsiones.

[Administrar grupos](https://notzeni.com/bot-para-grupos) · [Comandos](https://notzeni.com/comandos) · [Soporte](mailto:soporte@notzeni.com)

## Cómo permitir tareas y filtrar invitaciones

Imagina que administras un grupo de clase. Quieres conservar los enlaces a documentos y frenar las invitaciones a otros grupos. Haz primero esta prueba en un chat de ensayo con un compañero.

1. Avisa al grupo. Puedes copiar este mensaje de bienvenida.

   > ¡Bienvenido al curso! Comparte las tareas con el nombre de la materia. Si quieres invitar al grupo a otra comunidad, consulta primero con un administrador. Si se borra una tarea, avísanos por privado.

2. Consulta la [guía de filtros por plataforma](https://notzeni.com/bot-antilink-whatsapp). En el grupo de ensayo, configura la regla de WhatsApp con `/antilink bloquear whatsapp delete`. Activa inmediatamente `/antilink prueba 30m` y espera la confirmación antes de enviar enlaces.
3. Pide a un participante sin permisos de administrador que envíe un documento de prueba y una invitación a un grupo de ensayo. Durante la prueba solo la invitación debería quedar registrada por esta regla. Si se marca el documento, revisa los demás filtros.
4. Al terminar los 30 minutos vuelve a aplicarse el borrado configurado. Mantén la prueba fuera del grupo de clase hasta comprobar el resultado.

¿El problema son mensajes repetidos? Consulta [cómo configurar el antispam](https://notzeni.com/bot-antispam-whatsapp). Para elegir una herramienta, usa esta [comparativa de bots para grupos](https://notzeni.com/comparar-bots-para-grupos-whatsapp).
