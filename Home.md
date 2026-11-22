# 📍 Nearby Friends — Propuesta de Proyecto

**Ubicación en tiempo real entre amigos, 100 % serverless en AWS**
Proyecto académico · Repositorio: `FriendsFinders` · Ramas: `develop` (dev) y `production` (prod)

---

## 1. Título

**Nearby Friends (FriendsFinders): plataforma serverless de ubicación en tiempo real para descubrir amigos cercanos**

## 2. Descripción del proyecto

Nearby Friends es un backend serverless y un frontend web que permite a usuarios que dan su consentimiento (*opt-in*) compartir sus coordenadas GPS y ver, en tiempo real, qué amigos (y opcionalmente desconocidos) están dentro de un radio configurable (por defecto 5 millas).

El proyecto está inspirado en el capítulo 18 de *System Design Interview – Volume 2* ("Nearby Friends") y busca demostrar una arquitectura **correcta, barata y bien estructurada**, no escalar a tráfico de producción.

**Funcionalidades principales**

| # | Funcionalidad | Descripción |
|---|---|---|
| 1 | Autenticación | Amazon Cognito: crear cuenta con nombre, confirmar con código por correo, iniciar sesión (hosted UI o formularios propios de la página) y recuperar la contraseña. El `sub` de Cognito es el `userId`. |
| 2 | Ubicación en tiempo real | Conexión WebSocket persistente; el cliente envía `location.update` cada ~30 s. |
| 3 | Amigos cercanos | Lista con distancia en vivo y marca de tiempo de la última actualización. |
| 4 | Mapa radar | Pestaña *Map* dibujada con `<canvas>` (amigos por distancia y rumbo), sin servicios de mapas externos. |
| 5 | Descubrimiento | Búsqueda de desconocidos *discoverable* ordenados por cercanía, consultando solo las celdas de una cuadrícula de 0.1° (`geoCell`) en vez de escanear la tabla. |
| 6 | Solicitudes de amistad | Enviar, aceptar o rechazar. Los amigos se agregan solo por este flujo. |
| 7 | Perfil | Nombre visible (obligatorio para usar la app), bandera *discoverable* y foto de perfil (subida directa a S3 con URL prefirmada). |
| 8 | Configuración dinámica | Radio, TTL, intervalo y límites en AWS SSM Parameter Store. |
| 9 | Limpieza automática | TTL de DynamoDB elimina conexiones inactivas (10 min). |

**Decisiones de diseño clave**

- **3 Lambdas consolidadas** (`websocket-handler`, `rest-handler`, `fanout-handler`) → menos *cold starts* y despliegue más simple.
- **Sin VPC / sin NAT Gateway / sin Redis** → ahorro de ~$32–$80+ al mes; DynamoDB (con ubicación embebida + TTL) reemplaza al caché Redis.
- **DynamoDB Streams** dispara el *fan-out*: al cambiar la ubicación de un usuario, se calcula la distancia (Haversine, R = 3958.8 mi) y se empuja el dato a sus amigos conectados.
- **Amistades en su propia tabla `Friendships`** (un ítem por dirección, creados o borrados en una sola transacción DynamoDB) → los perfiles se leen pequeños, no hay límite de tamaño por usuario y los cambios concurrentes no se pisan.
- **Índice de cuadrícula `geoCell`** en `Connections` → `/nearby-strangers` consulta solo las celdas que pueden contener a alguien dentro del radio.
- **Terraform como única herramienta de IaC**, con el estado y su bloqueo en HCP Terraform (un workspace por entorno). Dos entornos, `dev` y `prod`, son stacks separados construidos con el mismo código y solo difieren en configuración.
- **CI/CD con GitHub Actions**: un push a `develop` despliega dev y un push a `production` despliega prod tras la aprobación de un revisor. AWS se accede por OIDC, con un rol por entorno y sin llaves de AWS guardadas.

**Alcance y fuera de alcance**

- ✅ Dentro: backend, frontend web de una página, infraestructura, CI/CD, pruebas, contenedor de desarrollo.
- ❌ Fuera: app móvil nativa, rutas/tiempos de viaje (solo distancia en línea recta), notificaciones push, escalado a producción.

**Costo estimado:** < $5–$10 USD/mes con tráfico académico (Lambda, DynamoDB *on-demand*, API Gateway por uso; Cognito gratis hasta 50 000 MAU).

---

## 3. Componentes y métodos

El sistema se organiza en tres Lambdas (capa de entrada), módulos utilitarios (capa de servicios/infraestructura) y modelos de dominio (`src/types/index.ts`).

### 3.1 Diagrama de clases

> Los módulos TypeScript son funciones exportadas; se representan como clases con estereotipo `<<module>>` para mostrar sus responsabilidades y dependencias.

```mermaid
classDiagram
direction LR

class WebSocketHandler {
  <<Lambda>>
  +handler(event) APIGatewayProxyResult
  -handleConnect(event, connectionId)
  -handleDisconnect(connectionId)
  -handleLocationUpdate(event, connectionId)
  -handleFriendsRefresh(connectionId)
  -rejectLocationUpdate(connectionId, message) APIGatewayProxyResult
  -verifyToken(token) string
  -buildNearbyFriendSnapshots(userId, lat, lng)
  -pickLatestLocatedConnection(conns)
}

class RestHandler {
  <<Lambda>>
  +handler(event) APIGatewayProxyResultV2
  -handleGetFriends(event)
  -handleRemoveFriend(event)
  -handleCreateFriendRequest(event)
  -handleGetFriendRequests(event)
  -handleAcceptFriendRequest(event)
  -handleDeclineFriendRequest(event)
  -handleGetProfile(event)
  -handleUpdateProfile(event)
  -handleGetUploadUrl(event)
  -handleNearbyFriends(event)
  -handleNearbyStrangers(event)
  -getAuthUserId(event) string
  -requireProfile(event)
}

class FanoutHandler {
  <<Lambda>>
  +handler(event DynamoDBStreamEvent)
  -processRecord(record, config, currentTime)
}

class Distance {
  <<module>>
  +haversine(lat1, lng1, lat2, lng2) number
  +isNearby(lat1, lng1, lat2, lng2, radiusMiles) boolean
}

class Validation {
  <<module>>
  +validateLocationUpdate(body) ValidationResult
}

class MessageUtils {
  <<module>>
  +parseLocationUpdate(body) LocationUpdateMessage
  +buildLocationPush(...) LocationPushMessage
  +buildInitResponse(friends) InitResponseMessage
}

class GeoCells {
  <<module>>
  +cellOf(lat, lng) string
  +cellsAround(lat, lng, radiusMiles) string[]
}

class ProfileValidation {
  <<module>>
  +validateProfileUpdate(body, userId) ProfileValidationResult
}

class Config {
  <<module>>
  +getConfig() AppConfig
}

class DynamoClient {
  <<module>>
  +putConnection(record)
  +deleteConnection(id)
  +getConnection(id)
  +getConnectionsByUserId(userId)
  +updateConnectionLocation(...)
  +getActiveConnections()
  +getConnectionsNear(...)
  +getUser(userId)
  +putUser(profile)
  +updateUser(userId, updates)
  +getFriends(userId)
  +getFriendCount(userId)
  +areFriends(userId, friendId) boolean
  +createFriendship(...) CreateFriendshipResult
  +removeFriendship(userId, friendId)
  +putFriendRequest(req)
  +getFriendRequest(id)
  +getFriendRequestsByToUser(userId)
  +deleteFriendRequest(id)
}

class Tracing {
  <<module>>
  +traced(client) client
}

class ApiGwClient {
  <<module>>
  +postToConnection(connectionId, data)
}

class S3Client {
  <<module>>
  +generateUploadUrl(userId) uploadUrl, s3Key
  +generateDownloadUrl(s3Key) string
}

class UserProfile {
  +userId string
  +displayName string
  +profilePictureKey string?
  +discoverable boolean
  +createdAt string
}
class ConnectionRecord {
  +connectionId string
  +userId string
  +latitude number?
  +longitude number?
  +timestamp string?
  +connectedAt string
  +expiresAt number
}
class FriendRequest {
  +requestId string
  +fromUserId string
  +toUserId string
  +status pending|accepted|declined
  +createdAt string
}
class NearbyFriendEntry {
  +friendId string
  +latitude number
  +longitude number
  +lastUpdated string
  +distanceMiles number
}
class NearbyFriendHttpEntry {
  +displayName string
  +profilePictureUrl string?
}
class NearbyStrangerEntry {
  +userId string
  +displayName string
  +profilePictureUrl string
  +distanceMiles number
}

NearbyFriendHttpEntry --|> NearbyFriendEntry

WebSocketHandler ..> Validation
WebSocketHandler ..> MessageUtils
WebSocketHandler ..> Distance
WebSocketHandler ..> Config
WebSocketHandler ..> DynamoClient
WebSocketHandler ..> ApiGwClient
RestHandler ..> Distance
RestHandler ..> Config
RestHandler ..> GeoCells
RestHandler ..> ProfileValidation
WebSocketHandler ..> GeoCells
RestHandler ..> DynamoClient
RestHandler ..> S3Client
FanoutHandler ..> Distance
FanoutHandler ..> MessageUtils
FanoutHandler ..> DynamoClient
FanoutHandler ..> ApiGwClient

DynamoClient ..> Tracing
S3Client ..> Tracing
ApiGwClient ..> Tracing
Config ..> Tracing

DynamoClient ..> UserProfile
DynamoClient ..> ConnectionRecord
DynamoClient ..> FriendRequest
RestHandler ..> NearbyFriendHttpEntry
RestHandler ..> NearbyStrangerEntry
WebSocketHandler ..> NearbyFriendEntry
```

### 3.2 Responsabilidad de cada componente

| Componente | Disparador | Responsabilidad |
|---|---|---|
| `websocket-handler` | API Gateway WebSocket (`$connect`, `$disconnect`, `location.update`, `friends.refresh`) | Verifica el JWT de Cognito vía JWKS dentro del handler, registra/elimina conexiones, valida y guarda la ubicación, devuelve el snapshot inicial de amigos cercanos. |
| `rest-handler` | API Gateway HTTP (autorizador JWT de Cognito) | Rutas `/friends`, `/nearby-friends`, `/nearby-strangers`, `/friend-requests`, `/users/{userId}/profile`, `/users/{userId}/profile-picture-upload-url`. |
| `fanout-handler` | DynamoDB Streams de `Connections` | Ante un cambio de ubicación calcula distancia a cada amigo conectado y envía `location.push` por `PostToConnection`. |
| `distance` | — | Haversine puro (3958.8 mi) y clasificación "cercano / no cercano". |
| `validation` | — | Latitud ∈ [-90, 90], longitud ∈ [-180, 180], timestamp obligatorio. |
| `config` | — | Lee los cinco parámetros SSM de su entorno a partir de una sola variable, `SSM_PREFIX` (por ejemplo `/nearby-friends-prod`), con valores por defecto si falla. |
| `dynamo-client` / `s3-client` / `apigw-client` | — | Envoltorios tipados de AWS SDK v3. |
| `tracing` | — | Envuelve los clientes del SDK con X-Ray para que cada llamada a AWS sea un subsegmento de la traza; no hace nada fuera de Lambda. |
| `scripts/render-frontend.js` | Pipeline de Frontend | Añade a `frontend/index.html` la configuración del entorno (Cognito, URLs de las APIs) leída de `terraform output`. |
| `frontend/index.html` | Navegador | SPA vanilla: login Cognito, WebSocket, pestañas Friends / Map / Discover / Requests / Profile. |

### 3.3 Contrato de mensajes WebSocket

| Dirección | Mensaje | Campos |
|---|---|---|
| Cliente → Servidor | `location.update` | `latitude`, `longitude`, `timestamp` |
| Cliente → Servidor | `friends.refresh` | — |
| Servidor → Cliente | `init.response` | `friends: NearbyFriendEntry[]` |
| Servidor → Cliente | `location.push` | `friendId`, `latitude`, `longitude`, `lastUpdated`, `distanceMiles` |

---

## 4. Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje / runtime | TypeScript (strict, ESNext, salida CommonJS) · Node.js 20 en Lambda |
| SDK | AWS SDK v3 modular (`client-dynamodb`, `lib-dynamodb`, `client-apigatewaymanagementapi`, `client-s3`, `s3-request-presigner`, `client-ssm`) |
| Seguridad | Amazon Cognito (OAuth 2.0 code flow), `jsonwebtoken` + `jwks-rsa` |
| Cómputo | AWS Lambda (3 funciones, 256 MB, timeout 30 s) |
| API | API Gateway v2 — WebSocket API y HTTP API (autorizador JWT) |
| Datos | Amazon DynamoDB (4 tablas, *on-demand*, Streams, TTL) |
| Archivos | Amazon S3 (fotos de perfil, hosting del frontend) + CloudFront (OAC) |
| Configuración | AWS SSM Parameter Store |
| Observabilidad | CloudWatch Logs (14 días en dev, 30 en prod) y alarmas de errores por Lambda; en prod, aviso por correo con SNS; trazas con AWS X-Ray; dashboard de métricas en CloudWatch |
| Frontend | HTML + CSS + JavaScript vanilla en un solo archivo, `<canvas>` para el radar |
| Build | `esbuild` (`scripts/build.js` → `dist/*.zip`) |
| IaC | Terraform (módulos, `terraform/envs/` por entorno), estado y bloqueo en HCP Terraform (organización `nearbyfriends`, ejecución Local) |
| CI/CD | GitHub Actions: `ci.yml` en cada PR y despliegue por entorno; OIDC con un rol por entorno (el token de HCP es el único secreto guardado) |
| Pruebas | Jest + ts-jest (unitarias), fast-check (propiedades, ≥ 100 iteraciones), `aws-sdk-client-mock` y `jsdom` (la página real contra una API simulada) |
| Contenedores | Ninguno: las Lambdas se empaquetan como `.zip` (ver §8) |

---

## 5. Recursos que se van a crear (diagrama de infraestructura)

Todos los recursos se declaran en `terraform/` con módulos: `api-gateway`, `lambda`, `dynamodb`, `cognito`, `frontend`, `iam`, `ssm`, `s3`, `monitoring`, más `cicd.tf` (OIDC).

### 5.1 Diagrama de infraestructura

> Diagrama generado a partir de [`Friend-finder_architecture.drawio`](https://github.com/FriendsFinder12/FriendsFinders/blob/develop/generated-diagrams/Friend-finder_architecture.drawio) con iconos oficiales de AWS.

![Diagrama de infraestructura AWS — Nearby Friends](Friend-finder_architecture.png)

### 5.2 Inventario de recursos

| Servicio | Recursos |
|---|---|
| Cognito | 1 User Pool, 1 dominio hosted UI, 2 app clients (web, mobile) |
| API Gateway v2 | 1 WebSocket API + stage + 4 rutas; 1 HTTP API + stage + autorizador JWT + 12 rutas |
| Lambda | 3 funciones, 1 *event source mapping* (Streams → fanout), permisos de invocación |
| DynamoDB | `Users`, `Friendships` (PK `userId`, SK `friendId`, GSI `friendId-index`), `Connections` (GSI `userId-index` y `geoCell-index`, TTL `expiresAt`, Streams `NEW_AND_OLD_IMAGES`), `FriendRequests` (GSI `toUserId`, `fromUserId`) |
| S3 | Bucket de fotos (cifrado, acceso público bloqueado), bucket del frontend |
| CloudFront | 1 distribución + Origin Access Control + política de bucket |
| SSM | `/nearby-friends/search-radius-miles`, `inactivity-ttl-seconds`, `location-update-interval-seconds`, `max-friends`, `nearby-strangers-limit` |
| IAM | 3 roles de ejecución con política de mínimo privilegio; un rol de despliegue por entorno, que solo asumen los jobs de su GitHub Environment; un único proveedor OIDC de GitHub por cuenta (lo crea el stack dev) |
| CloudWatch Dashboard | Un dashboard por entorno (`<proyecto>-overview`): invocaciones, errores, *throttles*, duración (promedio y p95) y memoria usada frente a la configurada de cada Lambda; requests, errores y latencia de API Gateway (REST y WebSocket); requests y errores de CloudFront. Lambda no expone CPU (escala con la memoria), por eso se muestran duración y memoria |
| X-Ray | Tracing activo en las 3 Lambdas: una traza por invocación y un subsegmento por cada llamada a DynamoDB, SSM, S3 o API Gateway. API Gateway no se puede trazar, así que la traza empieza en la Lambda |
| CloudWatch | 3 *log groups* y 3 alarmas de errores; en prod, un tema SNS con suscripción por correo (secreto `ALARM_EMAIL`) |
| AWS Budgets | Un presupuesto mensual de 10 USD para toda la cuenta, creado por el stack prod (`terraform/budget.tf`). Avisa por correo, al mismo `ALARM_EMAIL`, al llegar al 50 % y al 100 % del gasto real y cuando se prevé superar el 100 % |
| Estado de Terraform | HCP Terraform: organización `nearbyfriends`, workspaces `friendsfinders-dev` y `friendsfinders-prod` en modo de ejecución Local. No hay bucket de estado ni tabla de bloqueo |
| Protecciones de prod | Con `environment = "prod"`: protección contra borrado y recuperación a un punto en el tiempo en las 4 tablas, protección del user pool de Cognito y versionado del bucket de fotos |
| GitHub Environments | `develop` y `production`; `production` exige un revisor y solo acepta la rama `production`. Guardan `AWS_DEPLOY_ROLE_ARN` y los secretos `TF_TOKEN_APP_TERRAFORM_IO` y `ALARM_EMAIL` |

---

## 6. Diagrama de deployment

### 6.1 Pipeline de despliegue

Dos ramas de larga vida, dos entornos y **dos pipelines**: Backend y Frontend. `main` no despliega.

```mermaid
flowchart LR
  dev([👩‍💻 Desarrollador]) -->|PR + CI| develop[(rama develop)]
  develop -->|push| be_dev & fe_dev
  develop -->|PR + CI| production[(rama production)]
  production -->|push + aprobación| be_prod & fe_prod

  subgraph be_dev[Backend · Dev · Environment develop]
    direction TB
    a1[type-check + pruebas con cobertura + build] --> b1[OIDC → rol de dev]
    b1 --> c1[terraform plan + apply<br/>workspace friendsfinders-dev]
  end

  subgraph fe_dev[Frontend · Dev · Environment develop]
    direction TB
    d1[pruebas de la página en jsdom] --> e1[OIDC → rol de dev]
    e1 --> f1[página + configuración → S3<br/>invalidar CloudFront]
  end

  subgraph be_prod[Backend · Prod · Environment production]
    direction TB
    a2[type-check + pruebas con cobertura + build] --> b2[OIDC → rol de prod]
    b2 --> c2[terraform plan + apply<br/>workspace friendsfinders-prod]
  end

  subgraph fe_prod[Frontend · Prod · Environment production]
    direction TB
    d2[pruebas de la página en jsdom] --> e2[OIDC → rol de prod]
    e2 --> f2[página + configuración → S3<br/>invalidar CloudFront]
  end

  c1 --> awsdev[AWS: stack dev]
  f1 --> awsdev
  c2 --> awsprod[AWS: stack prod]
  f2 --> awsprod
  c1 <--> hcp[(HCP Terraform<br/>estado + bloqueo)]
  c2 <--> hcp
```

| Pipeline | Workflow | Se ejecuta cuando cambian | Qué hace |
|---|---|---|---|
| Backend | [`backend.yml`](https://github.com/FriendsFinder12/FriendsFinders/blob/develop/.github/workflows/backend.yml) | `src/`, `terraform/`, el build, las pruebas del backend | Pruebas con umbral de cobertura (la tabla se muestra en la página de cada ejecución) y build; después `terraform apply` |
| Frontend | [`frontend.yml`](https://github.com/FriendsFinder12/FriendsFinders/blob/develop/.github/workflows/frontend.yml) | `frontend/`, `scripts/render-frontend.js`, las pruebas del frontend | Pruebas jsdom; después publica la página en S3 y la invalida en CloudFront |

En cada pipeline, un push a `develop` ejecuta el job `Dev` y un push a `production` el job `Prod`, y las pruebas corren antes del job que espera la aprobación: el revisor de producción aprueba con las pruebas ya en verde. La página la publica el pipeline de Frontend, no Terraform: `scripts/render-frontend.js` le añade la configuración del entorno (Cognito, URLs de las APIs) leída de `terraform output`. Como esa configuración la crea el backend, la primera vez que existe un entorno se ejecuta Backend y después Frontend, y si el backend reemplaza el cliente de Cognito o una API, Frontend se ejecuta a mano desde la pestaña Actions.

Cada pull request hacia `develop` o `production` ejecuta además [`ci.yml`](https://github.com/FriendsFinder12/FriendsFinders/blob/develop/.github/workflows/ci.yml): type-check, pruebas, build, `terraform fmt` y `terraform validate`. No ejecuta `terraform plan`, porque necesita el token de HCP y acceso a AWS, que solo tienen los jobs de despliegue. El revisor de `production` aprueba sin ver el plan; lo que llega a producción ya se desplegó antes en dev.

### 6.2 Diagrama de despliegue (nodos físicos/lógicos)

```mermaid
flowchart TB
  subgraph client[Dispositivo del usuario]
    br[Navegador<br/>index.html + canvas]
  end
  subgraph gh[GitHub]
    repo[Repositorio]
    subgraph runner[Runners de Actions]
      be[Pipeline Backend<br/>pruebas + build + terraform apply]
      fe[Pipeline Frontend<br/>pruebas + publicar la página]
    end
  end
  subgraph hcp[HCP Terraform]
    st[(estado + bloqueo<br/>1 workspace por entorno)]
  end
  subgraph aws[Cuenta AWS]
    subgraph global[Edge]
      cf[CloudFront]
    end
    subgraph region[us-east-1 — sin VPC]
      apigw[API Gateway WS + HTTP]
      lam[Lambdas nodejs20.x]
      ddb[(DynamoDB ×4)]
      s3[(S3 ×2)]
      cog[Cognito]
      ssm[SSM]
      cw[CloudWatch<br/>logs, alarmas, dashboard]
      xr[X-Ray<br/>trazas]
    end
  end
  br --> cf
  br --> apigw
  apigw --> lam --> ddb
  lam --> s3
  lam --> ssm
  lam -.logs y métricas.-> cw
  lam -.trazas.-> xr
  br --> cog
  repo --> be
  repo --> fe
  be -->|OIDC + Terraform| region
  be <--> st
  fe -->|OIDC: página en S3 + invalidar| cf
  fe -->|lee los outputs| st
```

El pipeline de Backend crea y actualiza la infraestructura; el de Frontend solo publica la página en el bucket del frontend y le pide a CloudFront que olvide la copia anterior. Las trazas y las métricas las generan las Lambdas por sí solas, sin que el navegador intervenga.

---

## 7. Pruebas unitarias

**Estado actual:** 26 suites y 691 pruebas, todas en verde (`npm test`). AWS nunca se llama desde una prueba. `type-check`, las pruebas y el build corren en cada pull request (`ci.yml`) y antes de cada despliegue (el pipeline de Backend ejecuta las pruebas del backend y el de Frontend las de la página). El umbral de cobertura (80 % en `src/utils`, 70 % en el resto) se comprueba con `npm run test:coverage`, que CI ejecuta en cada pull request. Los porcentajes no se quedan en el log: `scripts/coverage-summary.js` escribe una tabla con el total y cada archivo en el resumen de cada ejecución de `CI` y del pipeline de Backend (también cuando un umbral falla), y el pipeline de Backend guarda el informe HTML como artefacto durante 14 días.

**Herramientas:** Jest + ts-jest (unitarias), fast-check (propiedades, mínimo 100 ejecuciones), `aws-sdk-client-mock` para los envoltorios de `src/utils`, `jest.mock()` para los handlers y `jsdom` (serie 26) para abrir `frontend/index.html` contra una API simulada.

**Estructura actual**

```
tests/
├── unit/        distance, validation, message-utils, config, profile-validation, geo-cells,
│                dynamo-client, s3-client, apigw-client, tracing, render-frontend, coverage-summary,
│                api-routes,
│                websocket-handler, fanout-handler,
│                rest-handler.friends / .nearby / .profiles
├── property/    distance, validation, message, geo-cells, profile-validation
├── frontend/    accounts (crear cuenta, código, contraseña), names (nombres, nunca ids)
└── helpers/     page.ts, rest-events.ts
```

**Casos principales**

| Módulo | Pruebas |
|---|---|
| `distance` | Haversine = 0 para el mismo punto; ≈ distancia conocida (p. ej. NYC–LA ≈ 2445 mi); `isNearby` en el borde exacto del radio. **Propiedades:** no negativa, simétrica, identidad; clasificación coherente con la comparación de distancia. |
| `validation` / `profile-validation` | Rechazan latitud o longitud fuera de rango, `NaN`, tipos incorrectos y nombre ausente o demasiado largo. **Propiedad:** aceptan ⇔ valores válidos. |
| `message-utils` | `parseLocationUpdate` lanza ante JSON inválido; **propiedad:** serializar → parsear devuelve el mensaje original (round-trip). |
| `geo-cells` | **Propiedad:** todo punto dentro del radio cae en una celda que se consulta. |
| `tracing` | Fuera de Lambda devuelve el cliente sin tocarlo; dentro de Lambda lo instrumenta con X-Ray. |
| `coverage-summary` | Convierte el informe de cobertura en una tabla con rutas relativas al repositorio, sin importar la mayúscula de la letra de unidad en Windows, y avisa cuando no hay datos. |
| `render-frontend` | Inyecta la configuración antes de `</head>`, nombra la salida de Terraform que falta y no deja que un valor cierre la etiqueta `<script>`. |
| `config` | Usa valores por defecto si SSM falla o el parámetro no existe, refresca la caché y valida los valores. |
| `websocket-handler` | Rechaza token inválido (401); `$connect` guarda `expiresAt = now + TTL`; `location.update` inválido responde 400; `friends.refresh` devuelve solo amigos dentro del radio. |
| `rest-handler` | 401 sin identidad; exige perfil con nombre; no permite solicitud a sí mismo ni duplicada; respeta `max-friends`; aceptar crea la amistad en ambos sentidos; strangers solo `discoverable` y ≤ límite; ruta desconocida → 404. |
| `fanout-handler` | Ignora registros sin cambio de ubicación; no notifica a amigos fuera del radio; maneja `GoneException` (conexión caduca). |
| Página web | Formulario de cuenta, confirmación con código, recuperación de contraseña, paso del nombre tras iniciar sesión y mensajes de error. |

**Criterios de aceptación:** `npm run test:coverage` en verde en CI en cada PR, con cobertura ≥ 80 % en `src/utils` y ≥ 70 % en el resto (los handlers). Hoy la cobertura es de 99,3 %.

---

## 8. Contenedores (Docker Hub)

**Decisión: descartado.** Las Lambdas se empaquetan como `.zip` con esbuild y se despliegan sin contenedores, y el CI corre en los *runners* de GitHub Actions con Node 20, así que una imagen de Docker no resolvería ningún problema real del proyecto: no habría nada que desplegar ni nada que el CI necesitara de ella. Mantenerla (Dockerfile, publicación en Docker Hub, secretos) añadiría trabajo y superficie sin beneficio. Los issues #37 y #38 se cerraron por esa razón.

Si en el futuro se quisiera, la forma natural sería desplegar las Lambdas como imágenes de contenedor en Amazon ECR, no en Docker Hub.

---

## 9. Estrategia de ramas

Dos ramas de larga vida, cada una ligada a un entorno, más ramas cortas por cambio. `main` conserva el historial inicial y no despliega.

```mermaid
gitGraph
  commit id: "main (histórica)"
  branch develop
  branch production
  checkout develop
  branch feat/ejemplo
  commit id: "feat: cambio atómico"
  commit id: "docs: documenta el cambio"
  checkout develop
  merge feat/ejemplo id: "PR → deploy dev"
  checkout production
  merge develop id: "PR → deploy prod"
```

| Rama | Propósito | Origen → Destino | Reglas |
|---|---|---|---|
| `main` | Historia inicial; **no despliega** | — | Sin protección ni cambios por ahora |
| `develop` | Integración. **Cada push despliega dev** | — | Protegida: solo vía PR con las dos comprobaciones de `ci.yml` en verde; sin push directo, force-push ni borrado, tampoco para administradores. Sin aprobaciones obligatorias |
| `production` | Producción. **Cada push despliega prod** tras la aprobación del revisor | `develop` → `production` | Protegida igual que `develop`; el PR viene de `develop` y el Environment `production` solo acepta esta rama |
| `feat/<desc>` · `fix/<desc>` | Funcionalidad o corrección | `develop` → `develop` | Un cambio por rama; se borra tras el merge |
| `chore/<desc>` · `docs/<desc>` · `test/<desc>` | Mantenimiento, documentación, pruebas | `develop` → `develop` | — |
| `hotfix/<desc>` | Error crítico en producción | `production` → `production` y `develop` | — |

**Convenciones**

- **Commits atómicos** y en formato Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`): una tarea lógica por commit, asunto de hasta 50 caracteres en imperativo y sin punto final, cuerpo a 72 columnas que explica qué cambia y por qué. El pie lleva `Closes #N` o `Refs #N`.
- **Pull Requests:** la descripción incluye `Closes #N`. GitHub solo cierra y vincula el issue cuando el PR apunta a la rama por defecto (`main`), así que los issues de PRs hacia `develop` se cierran a mano tras el merge.
- **Plantillas de PR y de issue:** descartadas (#42). GitHub solo las aplica desde la rama por defecto (`main`), que no se modifica. La definición de terminado (`type-check`, pruebas, build y documentación al día) está en `AGENTS.md`.
- **Nunca** se reescribe el historial de una rama ya publicada.

---

## 10. Plan de trabajo

Duración propuesta: **6 sprints de 1 semana** (ajustable al calendario del curso). Los hitos 1–3 ya están en gran parte implementados en el repositorio; el plan los trata como verificación/cierre y concentra el trabajo nuevo en pruebas, Docker, CI y documentación.


| Sprint | Hito | Entregable | Responsable (rol) |
|---|---|---|---|
| 1 | **M1 — Base y datos** | Proyecto TS, tipos, `distance`, `validation`, `config`; Terraform de DynamoDB, SSM, Cognito | Backend / DevOps |
| 2 | **M2 — Backend** | `websocket-handler` y `rest-handler` completos | Backend |
| 3 | **M3 — Tiempo real + UI** | `fanout-handler` con Streams; frontend con lista, radar, descubrir, solicitudes y perfil | Backend / Frontend |
| 4 | **M4 — Calidad** | Suites unitarias y de propiedades; cobertura ≥ 80 % en utilidades | QA / Backend |
| 5 | **M5 — DevOps** | Entornos dev y prod, estado en HCP, pipeline con pruebas y despliegue por rama (hecho); presupuesto de costos y protección de ramas (hecho); Docker descartado (§8); plantillas descartadas | DevOps |
| 6 | **M6 — Cierre** | Wiki de GitHub, PDF, demo en vivo, retrospectiva | Todos |

**Riesgos y mitigación**

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Costos AWS inesperados | Baja | Media | Sin VPC/NAT/Redis; presupuesto mensual de 10 USD con aviso por correo al 50 % y al 100 % del gasto y por previsión; `terraform destroy` tras la demo |
| Despliegue roto por un push a `develop` o `production` | Media | Alta | `ci.yml` en cada PR, dev se despliega antes que prod, aprobación manual en `production`, protecciones de borrado en prod y ramas `develop` y `production` protegidas (#41) |
| Desfase entre documentación y código | Media | Baja | Los documentos describen el sistema actual y se revisan en cada push (README, `docs/`, wiki, issues, roadmap y diagrama) |
| Conexiones WebSocket obsoletas (`GoneException`) | Media | Media | Manejo explícito en `fanout-handler` + TTL |
| Privacidad de la ubicación | Media | Alta | *Opt-in*, bandera `discoverable`, TTL de 10 min, solo coordenadas necesarias |

---

## 11. GitHub Project Board

**Nombre:** `Nearby Friends — Roadmap` ([ver tablero](https://github.com/orgs/FriendsFinder12/projects/1)) — GitHub Projects v2, vista *Board* + vista *Roadmap*.

**Columnas:** 📥 Backlog → 📋 Ready → 🚧 In Progress → 👀 In Review → ✅ Done

**Campos:** `Status`, `Milestone` (M1–M6) y `Labels`. La estimación en puntos va en el cuerpo de cada issue.

**Etiquetas:** `backend`, `frontend`, `infra`, `devops`, `testing`, `docs`, `bug`, `enhancement` y `epic`.

**Jerarquía del trabajo:** épica → historia → tarea.

| Nivel | En GitHub |
|---|---|
| Épica (PBI) | Un issue con la etiqueta `epic` por cada hito, M1 a M6 |
| Historia | Cada issue del hito, enlazado a su épica como *sub-issue*; GitHub muestra la barra de progreso |
| Tarea | La lista de verificación (`- [ ]`) del cuerpo de la historia, con sus criterios de aceptación |

Cada historia resuelta deja constancia de qué pull requests la resolvieron, en su propio cuerpo o en la tabla de su épica.

**Automatizaciones activas:** issue añadido → *Backlog*; PR vinculado a un issue → *In Review*; PR fusionado o issue cerrado → *Done*. Como los PR hacia `develop` no quedan vinculados al issue, el issue se cierra a mano tras el merge y entonces su tarjeta pasa a *Done*.

**Estado actual:** los issues de M1–M3 están cerrados, junto con la mayor parte de M4 y el trabajo de entornos y CI/CD de M5. Docker se descartó (#37, #38). Queda el cierre del proyecto (M6).

## 12. Issues

### Épicas

| Épica | Historias | Estado |
|---|---|---|
| [#118](https://github.com/FriendsFinder12/FriendsFinders/issues/118) Épica M1 — Base y datos | 11 | completa |
| [#119](https://github.com/FriendsFinder12/FriendsFinders/issues/119) Épica M2 — Backend | 9 | completa |
| [#120](https://github.com/FriendsFinder12/FriendsFinders/issues/120) Épica M3 — Tiempo real y frontend | 7 | completa |
| [#121](https://github.com/FriendsFinder12/FriendsFinders/issues/121) Épica M4 — Calidad | 12 | completa |
| [#117](https://github.com/FriendsFinder12/FriendsFinders/issues/117) Épica M5 — DevOps | 16 | completa |
| [#122](https://github.com/FriendsFinder12/FriendsFinders/issues/122) Épica M6 — Cierre | 6 | en curso |

Las historias de M1 a M3 se entregaron en los commits iniciales del repositorio y se registraron como issues después, por eso no tienen un PR propio.

Formato: `#` issue · **título** · etiquetas · estimación. Cada issue lleva criterios de aceptación y se vincula a su PR con `Closes #N`.

### M1 — Base y datos

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#4](https://github.com/FriendsFinder12/FriendsFinders/issues/4) | Inicializar proyecto TypeScript (tsconfig strict, jest, esbuild) | backend, devops | 2 |
| [#5](https://github.com/FriendsFinder12/FriendsFinders/issues/5) | Definir interfaces compartidas en `src/types/index.ts` | backend | 1 |
| [#6](https://github.com/FriendsFinder12/FriendsFinders/issues/6) | Implementar `haversine` e `isNearby` | backend | 2 |
| [#7](https://github.com/FriendsFinder12/FriendsFinders/issues/7) | Implementar `validateLocationUpdate` | backend | 1 |
| [#8](https://github.com/FriendsFinder12/FriendsFinders/issues/8) | Implementar loader de configuración SSM con defaults | backend | 2 |
| [#9](https://github.com/FriendsFinder12/FriendsFinders/issues/9) | Implementar `message-utils` (parse/build) | backend | 2 |
| [#10](https://github.com/FriendsFinder12/FriendsFinders/issues/10) | Implementar `dynamo-client`, `s3-client`, `apigw-client` | backend | 5 |
| [#11](https://github.com/FriendsFinder12/FriendsFinders/issues/11) | Terraform: tablas DynamoDB (Users, Connections, FriendRequests; después Friendships y `geoCell-index`) | infra | 3 |
| [#12](https://github.com/FriendsFinder12/FriendsFinders/issues/12) | Terraform: Cognito User Pool + clients web/mobile | infra | 3 |
| [#13](https://github.com/FriendsFinder12/FriendsFinders/issues/13) | Terraform: parámetros SSM y buckets S3 | infra | 2 |
| [#14](https://github.com/FriendsFinder12/FriendsFinders/issues/14) | Script de bootstrap del backend remoto de Terraform | devops | 2 |

### M2 — Backend

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#15](https://github.com/FriendsFinder12/FriendsFinders/issues/15) | `websocket-handler`: `$connect` con verificación JWT vía JWKS | backend | 5 |
| [#16](https://github.com/FriendsFinder12/FriendsFinders/issues/16) | `websocket-handler`: `$disconnect` y `friends.refresh` | backend | 2 |
| [#17](https://github.com/FriendsFinder12/FriendsFinders/issues/17) | `websocket-handler`: `location.update` con validación y TTL | backend | 3 |
| [#18](https://github.com/FriendsFinder12/FriendsFinders/issues/18) | `rest-handler`: CRUD de amigos (`GET`/`DELETE /friends`) | backend | 3 |
| [#19](https://github.com/FriendsFinder12/FriendsFinders/issues/19) | `rest-handler`: solicitudes de amistad (crear, listar, aceptar, rechazar) | backend | 5 |
| [#20](https://github.com/FriendsFinder12/FriendsFinders/issues/20) | `rest-handler`: perfil y URL prefirmada de foto | backend | 3 |
| [#21](https://github.com/FriendsFinder12/FriendsFinders/issues/21) | `rest-handler`: `/nearby-friends` y `/nearby-strangers` | backend | 5 |
| [#22](https://github.com/FriendsFinder12/FriendsFinders/issues/22) | Terraform: API Gateway (WebSocket + HTTP + autorizador JWT) | infra | 5 |
| [#23](https://github.com/FriendsFinder12/FriendsFinders/issues/23) | Terraform: Lambdas, roles IAM de mínimo privilegio | infra | 5 |

### M3 — Tiempo real y frontend

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#24](https://github.com/FriendsFinder12/FriendsFinders/issues/24) | `fanout-handler` con DynamoDB Streams y `PostToConnection` | backend | 5 |
| [#25](https://github.com/FriendsFinder12/FriendsFinders/issues/25) | Manejo de conexiones caducadas (`GoneException`) en fan-out | backend, bug | 2 |
| [#26](https://github.com/FriendsFinder12/FriendsFinders/issues/26) | Frontend: login con Cognito hosted UI | frontend | 3 |
| [#27](https://github.com/FriendsFinder12/FriendsFinders/issues/27) | Frontend: pestañas Friends, Discover, Requests, Profile | frontend | 5 |
| [#28](https://github.com/FriendsFinder12/FriendsFinders/issues/28) | Frontend: radar `<canvas>` por distancia y rumbo | frontend | 5 |
| [#29](https://github.com/FriendsFinder12/FriendsFinders/issues/29) | Terraform: S3 + CloudFront (OAC) + despliegue del frontend | infra | 3 |
| [#30](https://github.com/FriendsFinder12/FriendsFinders/issues/30) | CloudWatch: log groups y alarmas de error | infra | 2 |

### M4 — Calidad

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#31](https://github.com/FriendsFinder12/FriendsFinders/issues/31) | Pruebas unitarias: `distance`, `validation`, `message-utils`, `config` | testing | 3 |
| [#32](https://github.com/FriendsFinder12/FriendsFinders/issues/32) | Pruebas de propiedades (fast-check ≥ 100 iteraciones) | testing | 5 |
| [#33](https://github.com/FriendsFinder12/FriendsFinders/issues/33) | Pruebas unitarias de `websocket-handler` con mocks de AWS | testing | 5 |
| [#34](https://github.com/FriendsFinder12/FriendsFinders/issues/34) | Pruebas unitarias de `rest-handler` con mocks de AWS | testing | 5 |
| [#35](https://github.com/FriendsFinder12/FriendsFinders/issues/35) | Pruebas unitarias de `fanout-handler` | testing | 3 |
| [#36](https://github.com/FriendsFinder12/FriendsFinders/issues/36) | Umbral de cobertura en Jest (≥ 80 % utils / ≥ 70 % global) (hecho: `npm run test:coverage` en CI, PR #98) | testing, devops | 1 |

### M5 — DevOps

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#37](https://github.com/FriendsFinder12/FriendsFinders/issues/37) | Crear `Dockerfile` (Node 20 + Terraform + AWS CLI) (descartado: las Lambdas se despliegan como `.zip`) | devops | 3 |
| [#38](https://github.com/FriendsFinder12/FriendsFinders/issues/38) | Publicar imagen en Docker Hub desde GitHub Actions (descartado: no hay imagen que publicar) | devops | 3 |
| [#39](https://github.com/FriendsFinder12/FriendsFinders/issues/39) | Agregar `type-check` y `npm test` al workflow de CI (hecho en `ci.yml`, PR #94) | devops | 2 |
| [#40](https://github.com/FriendsFinder12/FriendsFinders/issues/40) | Workflow de PR: `terraform fmt`/`validate`/`plan` (`fmt` y `validate` hechos en `ci.yml`; el `plan` en PR se descartó por exigir secretos) | devops, infra | 3 |
| [#41](https://github.com/FriendsFinder12/FriendsFinders/issues/41) | Configurar protección de las ramas `develop` y `production` (hecho: PR y CI en verde, también para administradores) | devops | 1 |
| [#42](https://github.com/FriendsFinder12/FriendsFinders/issues/42) | Plantilla de PR y de issues (descartado: solo funcionan desde `main`, que no se modifica) | docs | 1 |
| [#43](https://github.com/FriendsFinder12/FriendsFinders/issues/43) | Presupuesto y alarma de costos en AWS (hecho: presupuesto de 10 USD al mes en prod, PR #99) | infra | 2 |

### M6 — Cierre

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#44](https://github.com/FriendsFinder12/FriendsFinders/issues/44) | Alinear los documentos con la implementación (4 tablas, con Friendships) | docs | 2 |
| [#45](https://github.com/FriendsFinder12/FriendsFinders/issues/45) | Redactar Wiki de GitHub (presentación del proyecto) | docs | 3 |
| [#46](https://github.com/FriendsFinder12/FriendsFinders/issues/46) | Generar PDF de la presentación | docs | 1 |
| [#47](https://github.com/FriendsFinder12/FriendsFinders/issues/47) | Actualizar diagramas (arquitectura, clases, deployment) (arquitectura con X-Ray, dashboard y pipelines, PR #110, #111 y #112; despliegue en §6.1 y §6.2; clases en §3.1 con `Tracing`) | docs | 2 |
| [#48](https://github.com/FriendsFinder12/FriendsFinders/issues/48) | Demo end-to-end con dos usuarios y retrospectiva | docs | 3 |
| [#49](https://github.com/FriendsFinder12/FriendsFinders/issues/49) | `terraform destroy` posterior a la entrega (control de costos) | infra | 1 |

### Trabajo posterior a M3

Issues creados después del plan inicial, con los PR que los resolvieron.

| # | Título | Etiquetas | PR |
|---|---|---|---|
| [#79](https://github.com/FriendsFinder12/FriendsFinders/issues/79) | Tabla Friendships con creación y borrado transaccionales | backend, infra | PR #68, #69 |
| [#80](https://github.com/FriendsFinder12/FriendsFinders/issues/80) | Índice `geoCell` para `/nearby-strangers` sin escaneo | backend, infra | PR #71, #72 |
| [#81](https://github.com/FriendsFinder12/FriendsFinders/issues/81) | Paginación de DynamoDB, refresco de SSM y URL firmada de S3 | backend, bug | PR #66, #67, #70 |
| [#82](https://github.com/FriendsFinder12/FriendsFinders/issues/82) | Nombre obligatorio y formularios de cuenta en el frontend | frontend | PR #75, #77 |
| [#83](https://github.com/FriendsFinder12/FriendsFinders/issues/83) | Pruebas de la página web con jsdom y de los envoltorios de AWS | testing, frontend | PR #65, #76 |
| [#84](https://github.com/FriendsFinder12/FriendsFinders/issues/84) | Reescribir README y `docs/` para el sistema actual | docs | PR #73, #74, #78 |
| [#86](https://github.com/FriendsFinder12/FriendsFinders/issues/86) | Terraform: entornos dev y prod separados (fase 1) | infra, devops | PR #87 |
| [#88](https://github.com/FriendsFinder12/FriendsFinders/issues/88) | Terraform: protecciones de producción (fase 2) | infra, devops | PR #89, #90 |
| [#91](https://github.com/FriendsFinder12/FriendsFinders/issues/91) | Terraform: estado y bloqueo en HCP Terraform | infra, devops | PR #92 |
| [#93](https://github.com/FriendsFinder12/FriendsFinders/issues/93) | CI/CD: workflows de CI y despliegue por entorno (fase 3) | infra, devops | PR #94 |
| [#95](https://github.com/FriendsFinder12/FriendsFinders/issues/95) | OIDC: el rol de despliegue no acepta el `sub` inmutable de GitHub | bug, infra, devops | PR #96 |
| [#101](https://github.com/FriendsFinder12/FriendsFinders/issues/101) | Trazas con AWS X-Ray en las Lambdas | infra, enhancement | PR #102, #103 |
| [#104](https://github.com/FriendsFinder12/FriendsFinders/issues/104) | Dashboard de métricas en CloudWatch | infra, enhancement | PR #105, #106 |
| [#107](https://github.com/FriendsFinder12/FriendsFinders/issues/107) | Pipeline de frontend separado del backend | devops, frontend | PR #108, #109 |
| [#114](https://github.com/FriendsFinder12/FriendsFinders/issues/114) | Cobertura de pruebas visible en los workflows | devops, testing | PR #115, #116 |
| [#123](https://github.com/FriendsFinder12/FriendsFinders/issues/123) | Las Lambdas no leen su configuración de SSM en dev y prod | bug, backend, infra | PR #124, #125 |

**Total:** 46 issues planificados (≈ 135 puntos de estimación) y 16 más de trabajo posterior.

---

## 13. Guion de la demostración

Recorrido de unos 20 minutos que sigue, en orden, los puntos que se evalúan. Cada paso dice qué mostrar y dónde. Las URLs de las aplicaciones son:

| Entorno | Aplicación |
|---|---|
| Dev | https://d3189hi5e1bys9.cloudfront.net |
| Prod | https://d109lnwte9163s.cloudfront.net |

### 13.1 Antes de empezar

Se prepara la víspera y se repasa diez minutos antes. Lo que se hace en vivo es solo el cambio, los pipelines y la consulta de AWS; las cuentas no se crean en vivo porque Cognito envía un código por correo.

- [ ] **Dos cuentas confirmadas** en dev y en prod, cada una con su nombre elegido y **amigas entre sí** (solicitud enviada y aceptada).
- [ ] **Dos ventanas** (una normal y una de incógnito), cada una con la sesión de uno de los usuarios.
- [ ] **Tráfico reciente en prod:** con ambos usuarios conectados, enviar ubicaciones unos cinco minutos antes (así hay trazas, métricas y memoria que mostrar). Coordenadas de ejemplo, a unas 0,7 millas entre sí: usuario A `20.6597, -103.3496` y usuario B `20.6697, -103.3496`.
- [ ] **Pestañas abiertas y ordenadas:** el repositorio (Pull requests), Actions, las dos URLs, el dashboard `nearby-friends-prod-overview` en CloudWatch, X-Ray traces y Logs Insights.
- [ ] **Rama local al día:** `git checkout develop && git pull`.
- [ ] **Ensayo completo la víspera** con el mismo cambio, y capturas de pantalla de cada paso como respaldo.
- [ ] Que nadie más fusione cambios en `develop` ni en `production` durante la demo.

### 13.2 Recorrido

| # | Tema | Qué decir y mostrar | Se evalúa |
|---|---|---|---|
| 1 | Descripción del proyecto (2 min) | Qué resuelve: compartir ubicación con amigos y verlos en un radar. Mostrar la app de prod con los dos usuarios y la sección 2 de esta wiki. | Descripción del proyecto |
| 2 | Tecnología (2 min) | Serverless sin VPC ni Redis: tres Lambdas, DynamoDB, API Gateway, Cognito, CloudFront. Mostrar el diagrama de la sección 5.1 y el de clases (3.1). | Descripción de la tecnología |
| 3 | Estrategia de ramas (1,5 min) | `feature → develop → production`: `develop` despliega dev y `production` despliega prod con aprobación. Las dos ramas están protegidas y no admiten push directo. Mostrar la sección 9 y *Settings → Branches*. `main` no se toca. | Estrategia de ramas |
| 4 | Cambio en el código (2 min) | Ver 13.3. | Realizar un cambio |
| 5 | Autorizar el PR (2 min) | Ver 13.4. | Autorizar el PR |
| 6 | Pipeline en dev (2 min) | Pestaña Actions: se ejecuta **Frontend**, con su job `Dev`. Explicar que **Backend** no corre, porque el cambio no toca el backend. Mostrar primero el job de pruebas y luego el de publicación. | Pipeline en Dev |
| 7 | Resultado de las pruebas (1 min) | Ver 13.5. | Resultado de las pruebas unitarias |
| 8 | La app en dev (1 min) | Abrir la URL de dev y recargar con Ctrl+F5: aparece el título nuevo en la pantalla de inicio de sesión. | Proyecto publicado en Dev |
| 9 | Aprobar a producción (2 min) | PR de `develop` a `production` (ver 13.4). En Actions, **Frontend → Prod** queda esperando; abrir *Review deployments*, marcar `production` y pulsar *Approve and deploy*. | Aprobar el pipeline a Prod |
| 10 | El cambio en producción (1 min) | Abrir la URL de prod y recargar con Ctrl+F5. La invalidación de CloudFront puede tardar uno o dos minutos. | Cambio en la URL pública |
| 11 | APM (3 min) | Ver 13.6. | Trazas, errores y mensajes |
| 12 | Métricas (2 min) | Ver 13.7. | CPU, memoria y requests |

### 13.3 El cambio de código

El cambio es el título de la pantalla de inicio, que se ve sin iniciar sesión. Ninguna prueba depende de ese texto.

```bash
git checkout develop && git pull
git checkout -b feat/welcome-title
# En frontend/index.html (línea 685) cambiar:
#   <h1>Find your people.</h1>
# por, por ejemplo:
#   <h1>Find your people, nearby.</h1>
git add frontend/index.html
git commit -m "feat(frontend): change the welcome title"
git push -u origin feat/welcome-title
gh pr create --base develop --title "feat(frontend): change the welcome title" --body "Changes the title of the welcome screen."
```

Como solo cambia `frontend/`, se ejecuta el pipeline de **Frontend** y no el de Backend: es el comportamiento previsto de dos pipelines separados.

### 13.4 Autorizar los PR

- Cada PR hacia `develop` o `production` debe pasar dos comprobaciones: `Type-check, test and build` y `Terraform format and validate`. Se muestran en la parte inferior del PR.
- Las ramas no exigen revisiones, solo las comprobaciones; aun así, para mostrar la autorización, **otro integrante aprueba el PR** (*Review changes → Approve*) antes de pulsar *Merge pull request*. El autor no puede aprobar su propio PR.
- Para llevar el cambio a producción:

```bash
gh pr create --base production --head develop --title "release: welcome title" --body "Promotes the new welcome title to production. Already checked in dev."
```

- Al fusionarlo, `production` pide la aprobación de un revisor del Environment antes de publicar.

### 13.5 Resultado de las pruebas

- En el PR, abrir *Details* de `Type-check, test and build`: el registro termina con las pruebas pasadas y la tabla de cobertura, y la página de la ejecución (*Summary*) la muestra con el total y cada archivo.
- En **Actions → Frontend**, el job `Test` ejecuta las pruebas de la página con jsdom.
- Para ver las pruebas del backend con su cobertura en un pipeline de despliegue: **Actions → Backend → Run workflow** sobre `develop`. Vuelve a desplegar dev sin cambios, así que es inocuo. En el *Summary* aparece la tabla y se puede descargar el informe HTML (`coverage-report-develop`).

### 13.6 APM: trazas, errores y mensajes

Con la app de prod usada en los minutos previos:

1. **Trazas.** CloudWatch → *X-Ray traces* → *Traces*, con el rango de la última hora. El mapa de servicios muestra las tres Lambdas y lo que llaman (DynamoDB, SSM, API Gateway, S3). Abrir una traza: la línea de tiempo enseña cada llamada a AWS como un subsegmento, con su duración.
2. **Errores.** En la barra de filtros, escribir `error` y ampliar el rango a unos días. Aparecen las trazas con una llamada marcada en rojo. Ejemplo real: un `GoneException` (410) al enviar `init.response`, que ocurre cuando el navegador cierra la conexión justo al abrirla; el código lo maneja y lo registra. Conviene tener una traza así localizada de antemano; no se puede provocar de forma fiable (conectar y recargar la página varias veces seguidas a veces lo consigue). X-Ray conserva las trazas 30 días.
3. **Mensajes.** CloudWatch → *Logs Insights*, grupo `/aws/lambda/nearby-friends-prod-websocket-handler`:

```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

Historia para contar: **la observabilidad encontró un fallo real.** Los registros de noviembre (días 16 y 21) muestran `Failed to load configuration from SSM ... AccessDeniedException`: las Lambdas no podían leer su configuración y usaban valores por defecto sin que nada lo avisara. Se corrigió (#123) y, tras el despliegue, la misma consulta ya no devuelve ese error y las trazas muestran la llamada a SSM con estado 200.

### 13.7 Métricas

Abrir CloudWatch → *Dashboards* → `nearby-friends-prod-overview`, con el rango de la última hora y tráfico reciente.

| Widget | Qué enseña |
|---|---|
| Lambda invocations, errors, throttles | Carga de cada función y si falla. |
| Lambda duration (promedio y p95) | Tiempo de respuesta. |
| Lambda memory used | Memoria usada frente a los 256 MB configurados. |
| REST API requests y latency | Requests y errores 4xx y 5xx de la API. |
| WebSocket connections and messages | Conexiones y mensajes en tiempo real. |
| CloudFront requests | Visitas a la aplicación web. |

**CPU:** Lambda no expone una métrica de CPU, porque se asigna en proporción a la memoria configurada. Por eso el dashboard muestra duración y memoria usada, que son los indicadores con los que se dimensiona y se factura una Lambda. Conviene decirlo antes de que lo pregunten.

### 13.8 Si algo falla

| Síntoma | Qué hacer |
|---|---|
| La URL no muestra el cambio | CloudFront tarda uno o dos minutos en invalidar; recargar con Ctrl+F5 y revisar que el paso `Publish the page` terminó en verde. |
| `Frontend → Prod` no avanza | Está esperando la aprobación: *Review deployments*. |
| Un pipeline falla | *Re-run failed jobs*. Si es el primero tras un cambio de infraestructura, ejecutar antes Backend y después Frontend. |
| Aún no hay trazas | Usar la app un minuto y ampliar el rango; X-Ray tarda unos instantes en indexarlas. |
| No hay ninguna traza con error | Usar la captura del ensayo, o los mensajes de Logs Insights. |
| La tabla de memoria sale vacía | Ampliar el rango de tiempo y generar tráfico. |

### 13.9 Después de la demostración

- Revertir el cambio del título con un PR más (o dejarlo, si se prefiere).
- Dar de baja la infraestructura con `terraform destroy` (issue #49).
- Anotar la retrospectiva (issue #48): qué salió bien, qué se complicó y qué se haría distinto.

---

*Documento generado a partir del estado del repositorio `FriendsFinders` (rama `develop`). Los elementos marcados como "propuesta" (las fechas) aún no están fijados.*
