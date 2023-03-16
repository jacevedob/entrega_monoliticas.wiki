## DOCUMENTACION FINAL 

### A. DIAGRAMACION DDD 

A continuación de disponen los diagramas correspondientes con las modificaciones. 
#### DIAGRAMA 1
![dominio_subdominios_Domicilios](https://user-images.githubusercontent.com/78054065/225545115-37506fc8-8d81-46c2-9996-a0aafa945ebd.png)

#### DIAGRAMA 2

![dominios_subdominiosCadenaSuministros_ContextMap](https://user-images.githubusercontent.com/78054065/225545009-34c21f03-9915-4d09-b511-58da6f76dfed.png)

### B. CARACTERISTICAS CUALITATIVAS Y CUANTITATIVAS

1. Se cuenta el la versión final con 5 microservicios trabajando de manera independiente, coordinados para brindar los servicios de ordenes y pedidos. 
2. Se incorporaron 4 tópicos : ordenes, pedidos, terceros, saga_log, saga_compensación
3. Se dispusieron 4 bases de datos para los microservicios ordenes, terceros, pedidos y saga. 
4. La independencia de cada microservicio permite romper la dependencia de este y que los servicios se sigan prestando mientras estos se recuperan. Para nuestro caso, se genera la orden y se envía la Hoja de ruta, si por alguna razón no se procesan más ordenes esto no afecta el proceso de hoja de ruta. 
5. El uso de los tópicos en un servicio como Pulsar, brinda la posibilidad de tener la lista de acciones a realizar, de la misma manera si un microservicio colapsa , al momento de recuperarse continua con las tareas asociadas a los tópicos sin afectar directamente las transacciones que se estén realizando. 
6. Notamos una desventaja en cuanta al consumo de recursos ya que se deben dispones instancias de bases de datos (4), componentes para los apis(3) mientras que vs un monolito solo sería una base de datos y 1 solo puerto de API. Pero así mismo el duplicar un componente es menos costoso que duplicar el monolito. 
7. El diseño y el uso de los patrones nos permitió visualizar y analizar los posibles resultados en una puesta en producción y validar que lo planteado si se podía implementar cumpliendo 100% con las espectativas planteadas. 


