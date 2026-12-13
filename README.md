# 02 Extensión Hello Server — `GET /api/info`

Copia de trabajo de Hello Server con un incremento TDD mínimo: una prueba
MockMvc que exige `GET /api/info` y su implementación en `HelloController`.
Sin dependencias, capas ni configuración nuevas.

## Entorno verificado

```bash
$ ./mvnw --version
Apache Maven 3.9.11
Java version: 25.0.4.1, vendor: Eclipse Adoptium
```

| Componente | Versión |
|---|---|
| Java (Temurin) | 25.0.4.1 |
| Maven Wrapper | 3.9.11 |
| Spring Boot | 4.0.5 |
| Tomcat embebido | 11.0.20 |

## Comandos

```bash
./mvnw --version                                          # línea base
./mvnw test                                               # base: 3 verdes
./mvnw test -Dtest=HelloControllerTest#servesInfo         # RED (incremento 1)
./mvnw test                                               # GREEN: 4 verdes (incremento 2)
./mvnw spring-boot:run                                    # en una terminal
curl --include http://localhost:8080/api/info             # en otra (incremento 3)
```

## Salida de pruebas

Línea base, antes del cambio: `Tests run: 3, Failures: 0` — `BUILD SUCCESS`.

RED — solo la prueba nueva; compila y falla porque el endpoint aún no existe:

```
[ERROR] HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

(En la respuesta MockMvc se lee además `No static resource api/info.`)

GREEN — suite completa tras la implementación mínima:

```
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

La prueba `servesInfo` exige estado `200`, `Content-Type` compatible con
`application/json`, `application` = `hello-server` y `purpose` =
`observe-server-execution`.

## Evidencia HTTP (textual y sanitizada)

```bash
$ curl --include http://localhost:8080/api/info
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 20:57:51 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

## Recorrido: de Tomcat al JSON

1. **Cliente HTTP (`curl`)**: es otro proceso, separado del servidor. Solo
   construye y envía una petición HTTP (bytes: método, ruta, cabeceras) y
   luego imprime la respuesta. No ejecuta código Java del servidor.
2. **Tomcat embebido**: `SpringApplication.run(...)` arranca un proceso
   persistente en el que Spring Boot embebe Tomcat, que escucha en el puerto
   8080 y recibe la petición por socket. Ese proceso es el servidor.
3. **Despacho MVC**: el `DispatcherServlet` de Spring MVC busca el manejador
   de `GET /api/info` y lo delega en `HelloController.info()`.
4. **Controlador**: el método devuelve en memoria JVM un
   `Map<String,String>` con `application` y `purpose`. Eso es solo un objeto
   Java dentro del servidor; todavía no ha salido por la red.
5. **Conversor JSON**: como el controlador es `@RestController`, Spring elige
   un `HttpMessageConverter` (el de Jackson) y *serializa* el mapa a texto
   JSON, fijando `Content-Type: application/json`. Tomcat escribe esos bytes
   como cuerpo de la respuesta `200` y `curl` los recibe e imprime.

**Por qué el mapa no viaja como objeto Java**: la red transmite bytes (texto),
no referencias a objetos de la JVM. El mapa vive únicamente en la memoria del
proceso servidor, y el cliente (curl o un navegador) es otro proceso sin esa
memoria ni esas clases. Para que cualquier cliente pueda interpretar la
respuesta, el servidor convierte el objeto a una representación neutral —JSON—
y envía esa representación; el cliente la lee como texto, no como un `Map`
Java.

## Declaración de IA

He usado IA para ayudarme con la documentación no en el código
