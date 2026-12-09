## Parte 1 — Transferencia de archivos: de la caja a contabilidad

**Evidencia:** ![Parte 1](evidencias/01-ventas.png)

**(a) ¿Cuánto vendió Café Nube en total y cuánto por producto?**

| Producto | Ventas (USD) |
| --- | ---: |
| café americano | 4.50 |
| jugo natural | 5.40 |
| sanduche mixto | 8.25 |
| **Total** | **18.15** |

**(b) Si la caja agrega una columna `descuento` entre `producto` y `cantidad`, ¿el total cambia, da error o queda igual? ¿Por qué? ¿Qué acuerdo deberían tener la caja y contabilidad para evitarlo?**

El total calculado puede cambiar y resultar incorrecto porque el comando utilizado lee las columnas según su posición. Al agregar la columna `descuento`, las posiciones de los datos cambian y el programa puede interpretar valores equivocados. Para evitarlo, caja y contabilidad deben acordar la estructura del archivo CSV y comunicar cualquier modificación antes de realizarla.

---

## Parte 2 — Base de datos compartida: caja y bodega

**Evidencia:** ![Parte 2](evidencias/02-sqlite.png)

**(a) ¿Cuánto pan ve la bodega después de la venta y cuánto tardó en enterarse?**

La bodega ve **35 unidades de pan** después de la venta de 5 unidades, ya que inicialmente había 40. El cambio se reflejó prácticamente de inmediato al consultar nuevamente la base de datos compartida.

**(b) Una ventaja y un riesgo concreto de este estilo para Café Nube.**

- Ventaja: Caja y bodega pueden consultar el mismo inventario actualizado sin intercambiar archivos manualmente.
- Riesgo: Si se modifica la estructura de la base de datos, alguna aplicación puede dejar de funcionar si sus consultas dependen de los nombres o las columnas anteriores.

---

## Parte 3 — Invocación remota: la API del menú

**Evidencia:** ![Parte 3](evidencias/03-api.png)

**(a) ¿Qué código HTTP devolvió cada consulta y qué significa cada uno?**

| Consulta | Código | Significado |
| --- | --- | --- |
| `menu.json` | 200 | La solicitud fue exitosa y el archivo está disponible. |
| `precios.json` | 404 | El archivo solicitado no fue encontrado en el servidor. |
| `menu.json` con el servidor apagado | 7 (código de salida de `curl`) | No se pudo establecer la conexión con el servidor. No se recibió una respuesta HTTP. |

**(b) ¿Qué le pasa a la app móvil cuando la API está apagada y qué servicio de AWS usarías para publicar esta API?**

La aplicación móvil no puede consultar los precios del menú y debe mostrar un mensaje indicando que el servicio no está disponible temporalmente, permitiendo volver a intentarlo. Utilizaría **Amazon API Gateway** para publicar y administrar la API, junto con AWS Lambda para ejecutar las funciones necesarias.

---

## Parte 4 — Mensajería: pedidos para cocina y caja

**Evidencia:** ![Parte 4](evidencias/04-colas.png)

**(a) ¿Por qué la app móvil no tuvo que esperar a que la cocina estuviera atendiendo?**

Porque el pedido se envía mediante mensajería y se procesa de forma asíncrona. La aplicación puede enviar el pedido y continuar sin esperar a que cocina termine de atenderlo.

**(b) ¿Qué pasa con los pedidos de la caja si la cocina se cae?**

Los pedidos de caja permanecen en su propia cola, por lo que no se pierden ni dependen de que cocina esté funcionando. En nuestra simulación, los tres pedidos quedaron guardados en `cola-caja/`. Los mensajes destinados a cocina pueden esperar hasta que ese servicio vuelva a estar disponible.

**(c) ¿Qué servicios de AWS harían el papel de `entrada/` y de las dos colas?**

Utilizaría **Amazon SNS** para representar `entrada/`, distribuyendo los mensajes a diferentes destinos, y **Amazon SQS** para representar las dos colas independientes: una para cocina y otra para caja.

---

## Parte 5 — Recomendación al dueño

Elige uno de los cuatro estilos (archivos, base de datos compartida, API o mensajería) y justifícalo con al menos dos criterios: acoplamiento, oportunidad del dato, sincronía o formato.

| Necesidad de Café Nube | Estilo que recomiendo | Justificación (2 criterios) | Servicio de AWS |
| --- | --- | --- | --- |
| Antes de cobrar, la caja debe confirmar al instante si queda pan. | API | Permite consultar el inventario actualizado en el momento y mantiene las aplicaciones separadas, reduciendo el acoplamiento. | Amazon API Gateway y AWS Lambda |
| Al cierre del día, contabilidad recibe todas las ventas. | Archivos | Permite enviar información por lotes al final del día y utilizar un formato CSV fácil de procesar. No necesita comunicación en tiempo real. | Amazon S3 |
| Un pedido de la app móvil debe avisar a cocina, caja y al programa de puntos, aunque alguno esté caído. | Mensajería | Permite enviar mensajes de forma asíncrona y mantener los servicios desacoplados. Las colas conservan los mensajes para procesarlos cuando cada servicio esté disponible. | Amazon SNS y Amazon SQS |

### Autoevaluación

- [ x] Respondí todas las preguntas (a), (b) y (c) de las partes 1 a 4.
- [ x] Mis capturas muestran mi usuario y mi puerto, y no muestran contraseñas.
- [x ] Hice al menos 5 commits etiquetados con el nombre de la carpeta.
- [ x] La revisión automática de Actions aparece en verde.

---

## Referencias

OpenAI. (2026). *ChatGPT*. https://chatgpt.com/