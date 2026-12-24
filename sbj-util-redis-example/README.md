# sbj-util-redis-example

Aplicación de ejemplo con Spring Boot que muestra cuatro patrones de caché con Redis usando la librería `sbj-util-redis`.

> English version: [README.en.md](README.en.md)

## Descripción

Este proyecto es una aplicación de demostración que enseña cómo implementar caché con Redis en Spring Boot de cuatro maneras distintas:

1. **Anotaciones de Spring Cache**: patrón sencillo y declarativo
2. **RedisCacheService**: control programático con retrollamadas
3. **CacheOperationBuilder.Factory**: API fluida para escenarios complejos
4. **Anotaciones de coalescencia**: unifica peticiones iguales para evitar avalanchas de caché

La aplicación administra cuatro entidades de dominio (productos, usuarios, cuentas y pedidos); cada una usa un patrón de caché distinto para poder compararlos.

## Características

- Cuatro patrones de caché con Redis
- Invalidación automática de la caché en las operaciones CRUD
- Actualización forzada de la caché
- Coalescencia de peticiones para escenarios de alta concurrencia
- Configuración STANDALONE, SENTINEL y CLUSTER
- TTL configurable por entidad
- API REST completa con CORS habilitado
- Verificación de salud de Redis
- Retrollamadas ante aciertos y fallos de caché
- Simulación de una operación lenta (3 s) para mostrar las ventajas de la caché

## Tecnologías

- **Java 21**
- **Spring Boot 4.1.2**
- **Spring Data Redis**
- **Maven**
- **Lombok**
- **sbj-util-redis-annotation 3.0.2 (`io.github.programming0026`)**
- **Jackson 3** (serialización JSON; el soporte de java.time viene integrado)

## Requisitos previos

- JDK 21 o superior
- Maven 3.9 o superior
- Servidor Redis (modo STANDALONE, SENTINEL o CLUSTER)
  - **STANDALONE** (por defecto): un solo Redis en `localhost:6379`, por ejemplo `docker run -d --name redis -p 6379:6379 redis:7-alpine`
  - **SENTINEL**: Redis Sentinel en los puertos 26379, 26380 y 26381 con el maestro «mymaster»
  - **CLUSTER**: Redis Cluster en los puertos 7000-7005

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/programming0026/sbj-util-redis-annotation.git
cd sbj-util-redis-annotation/sbj-util-redis-example
```

### 2. Configurar Redis

El ejemplo se ejecuta en modo STANDALONE (configuración por defecto), así que basta un solo Redis en `localhost:6379`:

```bash
docker run -d --name redis -p 6379:6379 redis:7-alpine
```

Para cambiar a SENTINEL o CLUSTER, edite `src/main/java/com/juniverse/redis/example/infrastructure/config/RedisConfig.java`: comente el bloque `@EnableRedisLibrary` activo y descomente el que necesite.

### 3. Instalar la librería

El ejemplo depende de `io.github.programming0026:sbj-util-redis-annotation:3.0.2`, que es el módulo `sbj-util-redis` de este repositorio. Instálela una vez en su repositorio local de Maven:

```bash
cd ../sbj-util-redis
mvn install
cd ../sbj-util-redis-example
```

### 4. Compilar el proyecto

```bash
mvn clean compile
```

### 5. Ejecutar la aplicación

```bash
mvn spring-boot:run
```

La aplicación estará disponible en `http://localhost:8080`

### 6. Generar el JAR ejecutable

```bash
mvn clean package
java -jar target/sbj-util-redis-example-3.0.2.jar
```

## Endpoints de la API

### Productos (anotaciones de Spring Cache)

```bash
# Obtener todos los productos (caché 10 min)
GET http://localhost:8080/api/v1/products

# Obtener un producto por ID
GET http://localhost:8080/api/v1/products/{id}

# Crear o actualizar un producto
POST http://localhost:8080/api/v1/products
Content-Type: application/json
{
  "name": "New Product",
  "mount": 99.99
}

# Eliminar un producto
DELETE http://localhost:8080/api/v1/products/{id}

# Limpiar toda la caché de productos
GET http://localhost:8080/api/v1/products/refresh
```

### Usuarios (RedisCacheService)

```bash
# Obtener todos los usuarios (caché 15 min)
GET http://localhost:8080/api/v1/users

# Obtener un usuario por ID (caché 30 min)
GET http://localhost:8080/api/v1/users/{id}

# Obtener un usuario forzando la actualización
GET http://localhost:8080/api/v1/users/{id}?forceRefresh=true

# Crear o actualizar un usuario
POST http://localhost:8080/api/v1/users
Content-Type: application/json
{
  "username": "newuser",
  "email": "newuser@example.com"
}

# Eliminar un usuario
DELETE http://localhost:8080/api/v1/users/{id}

# Limpiar toda la caché de usuarios
GET http://localhost:8080/api/v1/users/refresh
```

### Cuentas (CacheOperationBuilder.Factory)

```bash
# Obtener todas las cuentas (caché 10 min)
GET http://localhost:8080/api/v1/accounts

# Obtener una cuenta por ID (caché 20 min)
GET http://localhost:8080/api/v1/accounts/{id}

# Obtener una cuenta forzando la actualización
GET http://localhost:8080/api/v1/accounts/{id}?forceRefresh=true

# Crear o actualizar una cuenta
POST http://localhost:8080/api/v1/accounts
Content-Type: application/json
{
  "accountNumber": "ACC999999",
  "accountHolder": "John Doe",
  "balance": 5000.00,
  "accountType": "SAVINGS"
}

# Eliminar una cuenta
DELETE http://localhost:8080/api/v1/accounts/{id}

# Limpiar toda la caché de cuentas
GET http://localhost:8080/api/v1/accounts/refresh
```

### Pedidos (anotaciones de coalescencia)

```bash
# Obtener todos los pedidos (caché 3 min)
GET http://localhost:8080/api/v1/orders

# Obtener un pedido por ID (caché 5 min)
GET http://localhost:8080/api/v1/orders/{id}

# Obtener los pedidos de un cliente
GET http://localhost:8080/api/v1/orders/customer/{customerId}

# Obtener los pedidos por estado
GET http://localhost:8080/api/v1/orders/status/{status}

# Actualizar el estado de un pedido
PATCH http://localhost:8080/api/v1/orders/{id}/status?status=SHIPPED

# Limpiar la caché de estados de pedidos
DELETE http://localhost:8080/api/v1/orders/cache/clear
```

### Verificación de salud

```bash
# Consultar el estado de Redis
GET http://localhost:8080/api/health/redis
```

## Ejemplos de uso

### Ejemplo 1: verificar la caché (productos)

```bash
# Primera llamada: tarda 3 segundos (fallo de caché)
curl http://localhost:8080/api/v1/products

# Segunda llamada: instantánea (acierto de caché)
curl http://localhost:8080/api/v1/products

# Crear un producto nuevo
curl -X POST http://localhost:8080/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{"name":"New Product","mount":199.99}'

# Obtener la lista otra vez: tarda 3 segundos (la caché se invalidó)
curl http://localhost:8080/api/v1/products
```

### Ejemplo 2: actualización forzada (usuarios)

```bash
# Cargar en la caché
curl http://localhost:8080/api/v1/users/1

# Obtener desde la caché (instantáneo)
curl http://localhost:8080/api/v1/users/1

# Forzar la recarga desde la base de datos (3 segundos)
curl "http://localhost:8080/api/v1/users/1?forceRefresh=true"
```

### Ejemplo 3: retrollamadas (cuentas)

```bash
# Al obtener las cuentas verá en los logs:
# - "Cache hit" o "Cache miss", según corresponda
# - El saldo total calculado en las retrollamadas
curl http://localhost:8080/api/v1/accounts
```

### Ejemplo 4: coalescencia de peticiones (pedidos)

```bash
# Varias peticiones simultáneas al mismo endpoint
# se unifican en una sola consulta a la base de datos
curl http://localhost:8080/api/v1/orders/1 &
curl http://localhost:8080/api/v1/orders/1 &
curl http://localhost:8080/api/v1/orders/1 &
# Solo aparece una entrada de log "Fetching order from database"
```

## Arquitectura

El proyecto sigue una **arquitectura hexagonal (puertos y adaptadores)**. El dominio y la capa de aplicación son Java puro: no conocen Spring, Redis ni la librería. La caché es un detalle de infraestructura que se aplica con adaptadores que *decoran* el almacenamiento.

```
            ┌──────────── infraestructura ────────────┐
 HTTP ──▶   adapter/in/web  (controladores + DTO)
                    │ usa
                    ▼
            domain/port/in   (casos de uso)  ◀── implementa ── application/service
                                                                   │ usa
                                                                   ▼
            domain/port/out  (RepositoryPort, CachePort)
                    ▲ implementa
            adapter/out/cache (decorador con caché Redis) ──▶ adapter/out/persistence (memoria, lenta)
            └─────────────────────────────────────────┘
```

### Estructura de paquetes

```
com.juniverse.redis.example
├── domain/                                   # Núcleo: sin dependencias externas
│   ├── model/                                # Account, User, Product, Order, OrderItem
│   └── port/
│       ├── in/                               # Puertos de entrada: AccountUseCase, UserUseCase, ...
│       └── out/                              # Puertos de salida: *RepositoryPort, *CachePort
├── application/
│   └── service/                              # AccountService, UserService, ProductService, OrderService
└── infrastructure/
    ├── adapter/
    │   ├── in/web/                           # Controladores REST (Swagger) y dto/ con el mapeo al dominio
    │   └── out/
    │       ├── persistence/                  # Almacenamiento en memoria que simula una BD lenta
    │       └── cache/                        # Un adaptador por patrón de caché de la librería:
    │           ├── SpringCacheProductRepository.java           # @Cacheable / @CachePut / @CacheEvict
    │           ├── RedisCacheServiceUserRepository.java        # RedisCacheService
    │           ├── CacheOperationBuilderAccountRepository.java # CacheOperationBuilder.Factory
    │           └── CoalescingOrderRepository.java              # @CoalesceCacheable y compañía
    ├── config/
    │   ├── RedisConfig.java                  # @EnableRedisLibrary (STANDALONE / SENTINEL / CLUSTER)
    │   └── BeanConfig.java                   # Ensambla servicios, puertos y adaptadores
    └── util/
        └── Utility.java                      # simulateSlowService()
```

Cada adaptador de caché implementa a la vez el `RepositoryPort` y el `CachePort` de su entidad, y delega en el adaptador de persistencia. Para cambiar el almacenamiento o la estrategia de caché basta con otro adaptador: los servicios de aplicación no cambian. `HexagonalArchitectureTest` comprueba que `domain` y `application` no importen Spring, la librería ni la infraestructura.

### Patrones de caché implementados

#### 1. Productos: anotaciones de Spring Cache (`SpringCacheProductRepository`)

**Ventajas:**
- Sencillo y declarativo
- Familiar para quien conoce Spring
- Configuración centralizada del TTL

**Uso:**
```java
@Cacheable(value = "products", key = "'all'")
public List<Product> findAll() { ... }

@Caching(
    put = @CachePut(value = "products", key = "#result.id"),
    evict = @CacheEvict(value = "products", key = "'all'")
)
public Product save(Product product) { ... }
```

#### 2. Usuarios: RedisCacheService (`RedisCacheServiceUserRepository`)

**Ventajas:**
- Control programático
- TTL flexible por operación
- La actualización forzada es fácil de implementar

**Uso:**
```java
return Optional.ofNullable(redisCacheService.cacheable(
    CACHE_NAME,
    String.valueOf(id),
    () -> delegate.findById(id).orElse(null),
    Duration.ofMinutes(30)));
```

#### 3. Cuentas: CacheOperationBuilder.Factory (`CacheOperationBuilderAccountRepository`)

**Ventajas:**
- Máxima flexibilidad
- Retrollamadas para lógica adicional
- API fluida

**Uso:**
```java
return Optional.ofNullable(builderFactory.<Account>create()
    .cacheName(CACHE_NAME)
    .key(String.valueOf(id))
    .loader(() -> delegate.findById(id).orElse(null))
    .ttl(Duration.ofMinutes(20))
    .onCacheHit(acc -> log.info("Cache hit!"))
    .onCacheMiss(acc -> log.info("Cache miss!"))
    .cacheable());
```

#### 4. Pedidos: anotaciones de coalescencia (`CoalescingOrderRepository`)

**Ventajas:**
- Evita las avalanchas de caché
- Unifica las peticiones concurrentes
- TTL configurable por operación
- Caché condicional con SpEL
- Invalidación de caché por patrón

**Uso:**
```java
@CoalesceCacheable(
    value = "order",
    key = "#id",
    ttl = 300,
    condition = "#id > 0",
    cacheNull = false,
    coalesce = true
)
public Order findById(Long id) { ... }

@CoalesceCaching(
    put = @CoalescePut(value = "order", key = "#order.id", ttl = 300),
    evict = @CoalesceEvict(value = "order:status", key = "#order.status")
)
public Order save(Order order) { ... }

@CoalesceEvict(pattern = "'order:status:*'")
public void evictStatusSearches() { ... }
```

### Invalidación de la caché

Productos, usuarios y cuentas aplican el mismo patrón de invalidación:
- Al **crear o actualizar**: se actualiza la caché individual y se invalida la lista completa
- Al **eliminar**: se invalidan la caché individual y la lista completa

Así se mantiene la consistencia entre las consultas individuales y los listados.

Los pedidos son distintos: al actualizar uno se guarda su entrada individual y se invalida la búsqueda por su nuevo estado. El listado completo, las búsquedas por cliente y las de otros estados se renuevan al caducar su TTL. No hay borrado de pedidos.

## Configuración

### TTL por servicio

| Servicio | Método | TTL individual | TTL de la lista |
|---------|--------|----------------|----------|
| Productos | `@Cacheable` | 10 minutos | 10 minutos |
| Usuarios | `RedisCacheService` | 30 minutos | 15 minutos |
| Cuentas | `CacheOperationBuilder` | 20 minutos | 10 minutos |
| Pedidos | `@CoalesceCacheable` | 5 minutos | 3 minutos |

Las búsquedas de pedidos por cliente duran 4 minutos y por estado, 2.

### Modos de Redis

#### STANDALONE (actual)
```java
@EnableRedisLibrary(
    hostEntries = {
        @HostEntry(host = "${redis.host}", port = 6379)
    },
    userName = "${redis.username:}",
    pwd = "${redis.password:}",
    mode = Mode.STANDALONE,
    ttlEntries = {
        @TTLEntry(name = "${cache.products.name}", ttl = 10)
    }
)
```

#### SENTINEL (alternativa)
```java
@EnableRedisLibrary(
    hostEntries = {
        @HostEntry(host = "localhost", port = 26379),
        @HostEntry(host = "localhost", port = 26380),
        @HostEntry(host = "localhost", port = 26381)
    },
    mode = Mode.SENTINEL,
    sentinelMaster = "mymaster",
    ttlEntries = {
        @TTLEntry(name = "products", ttl = 10)
    }
)
```

#### CLUSTER (alternativa)
```java
@EnableRedisLibrary(
    hostEntries = {
        @HostEntry(host = "localhost", port = 7000),
        @HostEntry(host = "localhost", port = 7001),
        // ... puertos 7002-7005
    },
    mode = Mode.CLUSTER,
    ttlEntries = {
        @TTLEntry(name = "products", ttl = 10)
    }
)
```

## Notas importantes

### Configuración del TTL

`ttlEntries` de `@EnableRedisLibrary` fija el TTL por defecto de una caché (en minutos si no se indica `unit`). El ejemplo solo lo define para «products», que usa `@Cacheable`; los demás adaptadores indican el TTL en el código o en la anotación.

### Serialización

La librería guarda los valores como JSON con Jackson 3.

### Simulación de latencia

Todas las operaciones de base de datos simulan un retraso de 3 segundos (`Utility.simulateSlowService()`) para mostrar con claridad las ventajas de la caché.

### Coalescencia de peticiones

La anotación `@CoalesceCacheable` con `coalesce = true` garantiza que varias peticiones concurrentes por la misma clave de caché se unifiquen en una sola consulta a la base de datos, lo que evita avalanchas de caché cuando hay mucho tráfico.

## Pruebas

```bash
mvn test
```

82 pruebas unitarias que no necesitan Redis: servicios de aplicación (con los puertos simulados), adaptadores de caché (con `RedisCacheService` simulado y el `CacheOperationBuilder.Factory` real), adaptadores de persistencia, controladores (`MockMvc` en modo independiente), `Utility` y la regla de dependencias de la arquitectura hexagonal. El retraso de 3 segundos que simula una base de datos lenta se desactiva en las pruebas con la propiedad del sistema `example.slow-service-millis` (en `0` en la configuración de Surefire); también puede usarla para acelerar o ralentizar la aplicación en ejecución, por ejemplo `java -Dexample.slow-service-millis=500 -jar ...`.

Los endpoints también se pueden probar a mano con:
- curl
- Postman
- El navegador (para los endpoints GET)

## Licencia

Este proyecto es **código abierto** y se publica bajo la [Licencia APACHE v2.0](../LICENSE). Puedes usarlo, copiarlo, modificarlo, fusionarlo, publicarlo, distribuirlo, sublicenciarlo e incluso venderlo, siempre que conserves el aviso de copyright y el texto de la licencia. Las condiciones completas están en [LICENSE](../LICENSE).

## Autor

**Java Universe**
- GitHub: [@programming0026](https://github.com/programming0026)

## Enlaces

- `sbj-util-redis` (en este repositorio): instálela con `mvn install` antes de compilar este ejemplo
- [Documentación de Spring Boot](https://spring.io/projects/spring-boot)
- [Spring Data Redis](https://spring.io/projects/spring-data-redis)

¡Si este proyecto le fue útil, déjele una estrella en GitHub!
