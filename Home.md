# 📍 Nearby Friends — Propuesta de Proyecto

**Ubicación en tiempo real entre amigos, 100 % serverless en AWS**
Proyecto académico · Repositorio: `FriendsFinders` · Rama de trabajo: `develop`

---

## 1. Título

**Nearby Friends (FriendsFinders): plataforma serverless de ubicación en tiempo real para descubrir amigos cercanos**

## 2. Descripción del proyecto

Nearby Friends es un backend serverless y un frontend web que permite a usuarios que dan su consentimiento (*opt-in*) compartir sus coordenadas GPS y ver, en tiempo real, qué amigos (y opcionalmente desconocidos) están dentro de un radio configurable (por defecto 5 millas).

El proyecto está inspirado en el capítulo 18 de *System Design Interview – Volume 2* ("Nearby Friends") y busca demostrar una arquitectura **correcta, barata y bien estructurada**, no escalar a tráfico de producción.

**Funcionalidades principales**

| # | Funcionalidad | Descripción |
|---|---|---|
| 1 | Autenticación | Registro / inicio de sesión con Amazon Cognito (hosted UI en web, SDK en móvil). El `sub` de Cognito es el `userId`. |
| 2 | Ubicación en tiempo real | Conexión WebSocket persistente; el cliente envía `location.update` cada ~30 s. |
| 3 | Amigos cercanos | Lista con distancia en vivo y marca de tiempo de la última actualización. |
| 4 | Mapa radar | Pestaña *Map* dibujada con `<canvas>` (amigos por distancia y rumbo), sin servicios de mapas externos. |
| 5 | Descubrimiento | Búsqueda de desconocidos *discoverable* ordenados por cercanía. |
| 6 | Solicitudes de amistad | Enviar, aceptar o rechazar. Los amigos se agregan solo por este flujo. |
| 7 | Perfil | Nombre visible, bandera *discoverable* y foto de perfil (subida directa a S3 con URL prefirmada). |
| 8 | Configuración dinámica | Radio, TTL, intervalo y límites en AWS SSM Parameter Store. |
| 9 | Limpieza automática | TTL de DynamoDB elimina conexiones inactivas (10 min). |

**Decisiones de diseño clave**

- **3 Lambdas consolidadas** (`websocket-handler`, `rest-handler`, `fanout-handler`) → menos *cold starts* y despliegue más simple.
- **Sin VPC / sin NAT Gateway / sin Redis** → ahorro de ~$32–$80+ al mes; DynamoDB (con ubicación embebida + TTL) reemplaza al caché Redis.
- **DynamoDB Streams** dispara el *fan-out*: al cambiar la ubicación de un usuario, se calcula la distancia (Haversine, R = 3958.8 mi) y se empuja el dato a sus amigos conectados.
- **Amigos embebidos en `Users`** (`friendIds`, `friendshipDates`) → una sola `GetItem` por consulta.
- **Terraform como única herramienta de IaC**, estado remoto en S3 + bloqueo en DynamoDB, CI/CD con GitHub Actions y OIDC (sin llaves estáticas).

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
}

class FanoutHandler {
  <<Lambda>>
  +handler(event DynamoDBStreamEvent)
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
  +batchGetConnections(ids)
  +getActiveConnections()
  +getUser(userId)
  +putUser(profile)
  +updateUser(userId, updates)
  +getFriends(userId)
  +putFriendship(userId, friendId)
  +deleteFriendship(userId, friendId)
  +getFriendCount(userId)
  +putFriendRequest(req)
  +getFriendRequest(id)
  +getFriendRequestsByToUser(userId)
  +deleteFriendRequest(id)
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
  +friendIds string[]?
  +friendshipDates Map?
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
RestHandler ..> DynamoClient
RestHandler ..> S3Client
FanoutHandler ..> Distance
FanoutHandler ..> MessageUtils
FanoutHandler ..> DynamoClient
FanoutHandler ..> ApiGwClient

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
| `config` | — | Lee parámetros SSM con valores por defecto. |
| `dynamo-client` / `s3-client` / `apigw-client` | — | Envoltorios tipados de AWS SDK v3. |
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
| Datos | Amazon DynamoDB (3 tablas, *on-demand*, Streams, TTL) |
| Archivos | Amazon S3 (fotos de perfil, hosting del frontend) + CloudFront (OAC) |
| Configuración | AWS SSM Parameter Store |
| Observabilidad | CloudWatch Logs y alarmas de errores por Lambda |
| Frontend | HTML + CSS + JavaScript vanilla en un solo archivo, `<canvas>` para el radar |
| Build | `esbuild` (`scripts/build.js` → `dist/*.zip`) |
| IaC | Terraform 1.9 (módulos), estado remoto S3 + tabla de bloqueo DynamoDB |
| CI/CD | GitHub Actions + OIDC (sin llaves estáticas) |
| Pruebas | Jest + ts-jest (unitarias), fast-check (propiedades, ≥ 100 iteraciones) |
| Contenedores | Docker + Docker Hub (entorno reproducible de desarrollo/CI — ver §8) |

---

## 5. Recursos que se van a crear (diagrama de infraestructura)

Todos los recursos se declaran en `terraform/` con módulos: `api-gateway`, `lambda`, `dynamodb`, `cognito`, `frontend`, `frontend-deploy`, `iam`, `ssm`, `s3`, `monitoring`, más `cicd.tf` (OIDC).

### 5.1 Diagrama de infraestructura

```mermaid
flowchart TB
  user([👤 Usuario<br/>Navegador / Móvil])

  subgraph edge[Entrega del frontend]
    cf[CloudFront<br/>+ OAC]
    s3fe[(S3<br/>frontend<br/>index.html)]
  end

  subgraph auth[Identidad]
    cog[Cognito User Pool<br/>+ Hosted UI<br/>clients web / mobile]
  end

  subgraph api[API Gateway v2]
    ws[WebSocket API<br/>$connect · $disconnect<br/>location.update · friends.refresh]
    http[HTTP API<br/>JWT authorizer]
  end

  subgraph compute[AWS Lambda · Node.js 20]
    wsh[websocket-handler]
    rest[rest-handler]
    fan[fanout-handler]
  end

  subgraph data[Datos]
    users[(DynamoDB<br/>Users)]
    conn[(DynamoDB<br/>Connections<br/>GSI userId-index · TTL · Streams)]
    fr[(DynamoDB<br/>FriendRequests<br/>GSI toUserId / fromUserId)]
    s3pp[(S3<br/>profile-pictures)]
  end

  ssm[[SSM Parameter Store<br/>5 parámetros]]
  cw[CloudWatch<br/>Logs + Alarmas]
  iam{{IAM roles<br/>uno por Lambda}}

  user -->|HTTPS| cf --> s3fe
  user -->|OAuth code flow| cog
  user -->|WSS + token| ws
  user -->|HTTPS + Bearer| http
  http -. valida JWT .-> cog
  ws --> wsh
  http --> rest
  wsh -. JWKS .-> cog
  wsh --> conn
  wsh --> users
  rest --> users
  rest --> fr
  rest --> conn
  rest --> s3pp
  user -. PUT URL prefirmada .-> s3pp
  conn == DynamoDB Streams ==> fan
  fan --> users
  fan -->|PostToConnection| ws
  wsh & rest & fan -.-> ssm
  wsh & rest & fan -.-> cw
  iam -.-> compute
```

### 5.2 Inventario de recursos

| Servicio | Recursos |
|---|---|
| Cognito | 1 User Pool, 1 dominio hosted UI, 2 app clients (web, mobile) |
| API Gateway v2 | 1 WebSocket API + stage + 4 rutas; 1 HTTP API + stage + autorizador JWT + 12 rutas |
| Lambda | 3 funciones, 1 *event source mapping* (Streams → fanout), permisos de invocación |
| DynamoDB | `Users`, `Connections` (GSI `userId-index`, TTL `expiresAt`, Streams `NEW_AND_OLD_IMAGES`), `FriendRequests` (GSI `toUserId`, `fromUserId`) |
| S3 | Bucket de fotos (cifrado, acceso público bloqueado), bucket del frontend |
| CloudFront | 1 distribución + Origin Access Control + política de bucket |
| SSM | `/nearby-friends/search-radius-miles`, `inactivity-ttl-seconds`, `location-update-interval-seconds`, `max-friends`, `nearby-strangers-limit` |
| IAM | 3 roles de ejecución con política de mínimo privilegio; proveedor OIDC de GitHub + rol de despliegue |
| CloudWatch | 3 *log groups* y 3 alarmas de errores |
| Backend Terraform | Bucket S3 de estado + tabla DynamoDB de bloqueo (`scripts/bootstrap-tf-backend.sh`) |

---

## 6. Diagrama de deployment

### 6.1 Pipeline de despliegue

```mermaid
flowchart LR
  dev([👩‍💻 Desarrollador]) -->|PR| develop[(rama develop)]
  develop -->|Merge aprobado| main[(rama main)]
  main -->|push dispara| gha

  subgraph gha[GitHub Actions · ubuntu-latest]
    direction TB
    a[checkout] --> b[setup-node 20 + npm ci]
    b --> c[type-check + npm test]
    c --> d[npm run build<br/>esbuild → dist/*.zip]
    d --> e[configure-aws-credentials<br/>OIDC → asume rol]
    e --> f[terraform init]
    f --> g[terraform apply -auto-approve]
  end

  g --> aws

  subgraph aws[AWS us-east-1]
    direction TB
    st[(S3 tfstate +<br/>DynamoDB lock)]
    l[Lambdas ×3]
    inf[API GW · Cognito · DynamoDB<br/>S3 · SSM · CloudWatch]
    fe[S3 frontend → CloudFront<br/>invalidación de caché]
  end

  g <--> st
  g --> l & inf & fe
```

> El paso `type-check + npm test` es una **mejora propuesta**: el workflow actual (`deploy.yml`) solo ejecuta `npm ci`, `npm run build` y `terraform apply`.

### 6.2 Diagrama de despliegue (nodos físicos/lógicos)

```mermaid
flowchart TB
  subgraph client[Dispositivo del usuario]
    br[Navegador<br/>index.html + canvas]
  end
  subgraph gh[GitHub]
    repo[Repositorio]
    runner[Runner Actions]
  end
  subgraph dh[Docker Hub]
    img[(nearby-friends-dev:latest)]
  end
  subgraph aws[Cuenta AWS]
    subgraph global[Edge]
      cf[CloudFront]
    end
    subgraph region[us-east-1 — sin VPC]
      apigw[API Gateway WS + HTTP]
      lam[Lambdas nodejs20.x]
      ddb[(DynamoDB ×3)]
      s3[(S3 ×2)]
      cog[Cognito]
      ssm[SSM]
    end
  end
  br --> cf
  br --> apigw
  apigw --> lam --> ddb
  lam --> s3
  lam --> ssm
  br --> cog
  repo --> runner
  img -. imagen de build/test .-> runner
  runner -->|OIDC + Terraform| region
```

---

## 7. Pruebas unitarias

**Estado actual:** `jest.config.ts` y los scripts `test`, `test:unit` y `test:property` ya existen, pero el directorio `tests/` **todavía no está creado**; las pruebas están planificadas en `docs/specs/tasks.md`. Este proyecto las entrega como parte del plan.

**Herramientas:** Jest + ts-jest (unitarias), fast-check (propiedades, mínimo 100 ejecuciones), mocks de AWS SDK (`aws-sdk-client-mock` o `jest.mock`).

**Estructura propuesta**

```
tests/
├── unit/
│   ├── distance.test.ts
│   ├── validation.test.ts
│   ├── message-utils.test.ts
│   ├── config.test.ts
│   ├── websocket-handler.test.ts
│   ├── rest-handler.test.ts
│   └── fanout-handler.test.ts
└── property/
    ├── distance.property.test.ts
    ├── validation.property.test.ts
    ├── message.property.test.ts
    └── ssm-config.property.test.ts
```

**Casos principales**

| Módulo | Pruebas |
|---|---|
| `distance` | Haversine = 0 para el mismo punto; ≈ distancia conocida (p. ej. NYC–LA ≈ 2445 mi); `isNearby` en el borde exacto del radio. **Propiedades:** no negativa, simétrica, identidad; clasificación coherente con la comparación de distancia. |
| `validation` | Rechaza lat > 90 / < −90, lng > 180 / < −180, `NaN`, tipos incorrectos, timestamp ausente. **Propiedad:** acepta ⇔ rangos válidos. |
| `message-utils` | `parseLocationUpdate` lanza ante JSON inválido; **propiedad:** serializar → parsear devuelve el mensaje original (round-trip). |
| `config` | Usa valores por defecto si SSM falla o el parámetro no existe; convierte a número. |
| `websocket-handler` | Rechaza token inválido (401); `$connect` guarda `expiresAt = now + TTL`; `location.update` inválido responde 400; `friends.refresh` devuelve solo amigos dentro del radio. |
| `rest-handler` | 401 sin identidad; no permite solicitud a sí mismo ni duplicada; respeta `max-friends`; aceptar crea amistad bidireccional; strangers solo `discoverable` y ≤ límite; ruta desconocida → 404. |
| `fanout-handler` | Ignora registros sin cambio de ubicación; no notifica a amigos fuera del radio; maneja `GoneException` (conexión caduca). |

**Criterios de aceptación:** `npm test` en verde en CI en cada PR, cobertura ≥ 80 % en `src/utils` y ≥ 70 % global.

---

## 8. Docker Hub

**Estado actual:** el repositorio **no contiene** Dockerfile; las Lambdas se empaquetan como `.zip` con esbuild, no como imágenes. Se propone usar Docker para tener un entorno **reproducible** de desarrollo/CI sin cambiar la arquitectura de despliegue.

**Imagen propuesta:** `<usuario-dockerhub>/nearby-friends-dev`

| Etiqueta | Contenido |
|---|---|
| `latest` / `x.y.z` | Node 20 + dependencias npm preinstaladas + Terraform 1.9.8 + AWS CLI |
| `test` | Igual que la anterior; `CMD ["npm","test"]` para correr las pruebas aisladas |

**Dockerfile propuesto (referencia)**

```dockerfile
FROM node:20-alpine AS base
RUN apk add --no-cache bash curl unzip aws-cli \
 && curl -fsSL https://releases.hashicorp.com/terraform/1.9.8/terraform_1.9.8_linux_amd64.zip -o /tmp/tf.zip \
 && unzip /tmp/tf.zip -d /usr/local/bin && rm /tmp/tf.zip
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npm", "test"]
```

**Flujo**

1. `docker build -t <usuario>/nearby-friends-dev:0.1.0 .`
2. `docker run --rm <usuario>/nearby-friends-dev:0.1.0` → ejecuta pruebas.
3. Job de GitHub Actions publica la imagen en Docker Hub al hacer *merge* a `main` (secretos `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`).
4. Los integrantes y el CI usan la misma imagen → "funciona en mi máquina" deja de ser un problema.

**Opcional (stretch):** `docker-compose` con DynamoDB Local para pruebas de integración sin tocar AWS.

---

## 9. Estrategia de ramas

Se usa **Git Flow simplificado**, coherente con las ramas ya existentes (`main`, `develop`) y los PR `chore/...` vistos en el historial.

```mermaid
gitGraph
  commit id: "init"
  branch develop
  checkout develop
  commit id: "docs: specs"
  branch feature/haversine-validation
  commit id: "feat: distance"
  commit id: "test: property"
  checkout develop
  merge feature/haversine-validation
  branch feature/websocket-handler
  commit id: "feat: ws"
  checkout develop
  merge feature/websocket-handler
  branch chore/docker
  commit id: "chore: Dockerfile"
  checkout develop
  merge chore/docker
  checkout main
  merge develop tag: "v0.1.0"
  branch hotfix/ttl-fix
  commit id: "fix: ttl"
  checkout main
  merge hotfix/ttl-fix tag: "v0.1.1"
  checkout develop
  merge hotfix/ttl-fix
```

| Rama | Propósito | Origen → Destino | Reglas |
|---|---|---|---|
| `main` | Producción. **Cada push despliega a AWS** | — | Protegida; solo vía PR desde `develop`/`hotfix`; CI verde; 1 aprobación. |
| `develop` | Integración | — | Protegida; solo vía PR; CI verde. |
| `feature/<issue>-<desc>` | Nueva funcionalidad | `develop` → `develop` | Una por issue; se borra tras el merge. |
| `fix/<issue>-<desc>` | Corrección no urgente | `develop` → `develop` | — |
| `chore/<desc>` · `docs/<desc>` · `test/<desc>` | Mantenimiento, documentación, pruebas | `develop` → `develop` | — |
| `hotfix/<desc>` | Error crítico en producción | `main` → `main` y `develop` | — |

**Convenciones**

- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- **Pull Requests:** plantilla con descripción, `Closes #N`, checklist (type-check, tests, `terraform plan`), mínimo una revisión.
- **Versionado:** *tags* semánticos `vX.Y.Z` en `main`.
- **Importante:** como `main` despliega automáticamente, nunca se hace *push* directo a `main`.

---

## 10. Plan de trabajo

Duración propuesta: **6 sprints de 1 semana** (ajustable al calendario del curso). Los hitos 1–3 ya están en gran parte implementados en el repositorio; el plan los trata como verificación/cierre y concentra el trabajo nuevo en pruebas, Docker, CI y documentación.

```mermaid
gantt
  title Plan de trabajo — Nearby Friends
  dateFormat  YYYY-MM-DD
  axisFormat  Sem %W
  section M1 Base y datos
  Setup, tipos, utilidades        :done, m1a, 2026-10-05, 4d
  Terraform: DynamoDB, SSM, Cognito :done, m1b, after m1a, 3d
  section M2 Backend
  websocket-handler               :done, m2a, 2026-10-12, 4d
  rest-handler                    :done, m2b, after m2a, 3d
  section M3 Tiempo real y frontend
  fanout-handler + Streams        :done, m3a, 2026-10-19, 3d
  Frontend SPA + radar            :done, m3b, after m3a, 4d
  section M4 Calidad
  Pruebas unitarias               :active, m4a, 2026-10-26, 4d
  Pruebas de propiedades          :m4b, after m4a, 3d
  section M5 DevOps
  Dockerfile + Docker Hub         :m5a, 2026-11-02, 3d
  CI: tests + build + deploy      :m5b, after m5a, 4d
  section M6 Cierre
  Wiki, PDF, diagramas            :m6a, 2026-11-09, 3d
  Demo y entrega                  :milestone, m6b, 2026-11-13, 1d
```

> Las fechas son ilustrativas (semana del 5 de octubre de 2026 como inicio); deben ajustarse al calendario real.

| Sprint | Hito | Entregable | Responsable (rol) |
|---|---|---|---|
| 1 | **M1 — Base y datos** | Proyecto TS, tipos, `distance`, `validation`, `config`; Terraform de DynamoDB, SSM, Cognito | Backend / DevOps |
| 2 | **M2 — Backend** | `websocket-handler` y `rest-handler` completos | Backend |
| 3 | **M3 — Tiempo real + UI** | `fanout-handler` con Streams; frontend con lista, radar, descubrir, solicitudes y perfil | Backend / Frontend |
| 4 | **M4 — Calidad** | Suites unitarias y de propiedades; cobertura ≥ 80 % en utilidades | QA / Backend |
| 5 | **M5 — DevOps** | Imagen en Docker Hub; pipeline con tests; protección de ramas | DevOps |
| 6 | **M6 — Cierre** | Wiki de GitHub, PDF, demo en vivo, retrospectiva | Todos |

**Riesgos y mitigación**

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Costos AWS inesperados | Baja | Media | Sin VPC/NAT/Redis; alarmas de presupuesto; `terraform destroy` tras la demo |
| Despliegue roto por push a `main` | Media | Alta | Ramas protegidas, tests en CI, `terraform plan` en PR |
| Desfase entre specs (`docs/specs`) y código (p. ej. 4 vs 3 tablas) | Media | Baja | Revisar docs en el hito M6 |
| Conexiones WebSocket obsoletas (`GoneException`) | Media | Media | Manejo explícito en `fanout-handler` + TTL |
| Privacidad de la ubicación | Media | Alta | *Opt-in*, bandera `discoverable`, TTL de 10 min, solo coordenadas necesarias |

---

## 11. GitHub Project Board

**Nombre:** `Nearby Friends — Roadmap` ([ver tablero](https://github.com/users/EmilioYbarra777/projects/2)) — GitHub Projects v2, vista *Board* + vista *Roadmap*.

**Columnas:** 📥 Backlog → 📋 Ready → 🚧 In Progress → 👀 In Review → ✅ Done

**Campos personalizados:** `Sprint` (iteración semanal), `Milestone` (M1–M6), `Prioridad` (P0/P1/P2), `Estimación` (1, 2, 3, 5, 8), `Área` (backend / frontend / infra / devops / docs / tests).

**Etiquetas:** `backend`, `frontend`, `infra`, `devops`, `testing`, `docs`, `bug`, `enhancement`, `P0`, `P1`, `P2`.

**Automatizaciones:** issue nuevo → *Backlog*; PR abierto → *In Review*; PR fusionado / issue cerrado → *Done*.

**Estado inicial sugerido:** los issues de M1–M3 ya están implementados en el código y se cierran tras validar; M4–M6 inician en *Backlog / Ready*.

## 12. Issues

Formato: `#` issue · **título** · etiquetas · estimación. Cada issue lleva criterios de aceptación y se vincula a su PR con `Closes #N`.

### M1 — Base y datos

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#4](https://github.com/sebastian0023/FriendsFinders/issues/4) | Inicializar proyecto TypeScript (tsconfig strict, jest, esbuild) | backend, devops | 2 |
| [#5](https://github.com/sebastian0023/FriendsFinders/issues/5) | Definir interfaces compartidas en `src/types/index.ts` | backend | 1 |
| [#6](https://github.com/sebastian0023/FriendsFinders/issues/6) | Implementar `haversine` e `isNearby` | backend | 2 |
| [#7](https://github.com/sebastian0023/FriendsFinders/issues/7) | Implementar `validateLocationUpdate` | backend | 1 |
| [#8](https://github.com/sebastian0023/FriendsFinders/issues/8) | Implementar loader de configuración SSM con defaults | backend | 2 |
| [#9](https://github.com/sebastian0023/FriendsFinders/issues/9) | Implementar `message-utils` (parse/build) | backend | 2 |
| [#10](https://github.com/sebastian0023/FriendsFinders/issues/10) | Implementar `dynamo-client`, `s3-client`, `apigw-client` | backend | 5 |
| [#11](https://github.com/sebastian0023/FriendsFinders/issues/11) | Terraform: tablas DynamoDB (Users, Connections, FriendRequests) | infra | 3 |
| [#12](https://github.com/sebastian0023/FriendsFinders/issues/12) | Terraform: Cognito User Pool + clients web/mobile | infra | 3 |
| [#13](https://github.com/sebastian0023/FriendsFinders/issues/13) | Terraform: parámetros SSM y buckets S3 | infra | 2 |
| [#14](https://github.com/sebastian0023/FriendsFinders/issues/14) | Script de bootstrap del backend remoto de Terraform | devops | 2 |

### M2 — Backend

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#15](https://github.com/sebastian0023/FriendsFinders/issues/15) | `websocket-handler`: `$connect` con verificación JWT vía JWKS | backend | 5 |
| [#16](https://github.com/sebastian0023/FriendsFinders/issues/16) | `websocket-handler`: `$disconnect` y `friends.refresh` | backend | 2 |
| [#17](https://github.com/sebastian0023/FriendsFinders/issues/17) | `websocket-handler`: `location.update` con validación y TTL | backend | 3 |
| [#18](https://github.com/sebastian0023/FriendsFinders/issues/18) | `rest-handler`: CRUD de amigos (`GET`/`DELETE /friends`) | backend | 3 |
| [#19](https://github.com/sebastian0023/FriendsFinders/issues/19) | `rest-handler`: solicitudes de amistad (crear, listar, aceptar, rechazar) | backend | 5 |
| [#20](https://github.com/sebastian0023/FriendsFinders/issues/20) | `rest-handler`: perfil y URL prefirmada de foto | backend | 3 |
| [#21](https://github.com/sebastian0023/FriendsFinders/issues/21) | `rest-handler`: `/nearby-friends` y `/nearby-strangers` | backend | 5 |
| [#22](https://github.com/sebastian0023/FriendsFinders/issues/22) | Terraform: API Gateway (WebSocket + HTTP + autorizador JWT) | infra | 5 |
| [#23](https://github.com/sebastian0023/FriendsFinders/issues/23) | Terraform: Lambdas, roles IAM de mínimo privilegio | infra | 5 |

### M3 — Tiempo real y frontend

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#24](https://github.com/sebastian0023/FriendsFinders/issues/24) | `fanout-handler` con DynamoDB Streams y `PostToConnection` | backend | 5 |
| [#25](https://github.com/sebastian0023/FriendsFinders/issues/25) | Manejo de conexiones caducadas (`GoneException`) en fan-out | backend, bug | 2 |
| [#26](https://github.com/sebastian0023/FriendsFinders/issues/26) | Frontend: login con Cognito hosted UI | frontend | 3 |
| [#27](https://github.com/sebastian0023/FriendsFinders/issues/27) | Frontend: pestañas Friends, Discover, Requests, Profile | frontend | 5 |
| [#28](https://github.com/sebastian0023/FriendsFinders/issues/28) | Frontend: radar `<canvas>` por distancia y rumbo | frontend | 5 |
| [#29](https://github.com/sebastian0023/FriendsFinders/issues/29) | Terraform: S3 + CloudFront (OAC) + despliegue del frontend | infra | 3 |
| [#30](https://github.com/sebastian0023/FriendsFinders/issues/30) | CloudWatch: log groups y alarmas de error | infra | 2 |

### M4 — Calidad

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#31](https://github.com/sebastian0023/FriendsFinders/issues/31) | Pruebas unitarias: `distance`, `validation`, `message-utils`, `config` | testing | 3 |
| [#32](https://github.com/sebastian0023/FriendsFinders/issues/32) | Pruebas de propiedades (fast-check ≥ 100 iteraciones) | testing | 5 |
| [#33](https://github.com/sebastian0023/FriendsFinders/issues/33) | Pruebas unitarias de `websocket-handler` con mocks de AWS | testing | 5 |
| [#34](https://github.com/sebastian0023/FriendsFinders/issues/34) | Pruebas unitarias de `rest-handler` con mocks de AWS | testing | 5 |
| [#35](https://github.com/sebastian0023/FriendsFinders/issues/35) | Pruebas unitarias de `fanout-handler` | testing | 3 |
| [#36](https://github.com/sebastian0023/FriendsFinders/issues/36) | Umbral de cobertura en Jest (≥ 80 % utils / ≥ 70 % global) | testing, devops | 1 |

### M5 — DevOps

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#37](https://github.com/sebastian0023/FriendsFinders/issues/37) | Crear `Dockerfile` (Node 20 + Terraform + AWS CLI) | devops | 3 |
| [#38](https://github.com/sebastian0023/FriendsFinders/issues/38) | Publicar imagen en Docker Hub desde GitHub Actions | devops | 3 |
| [#39](https://github.com/sebastian0023/FriendsFinders/issues/39) | Agregar `type-check` y `npm test` al workflow de CI | devops | 2 |
| [#40](https://github.com/sebastian0023/FriendsFinders/issues/40) | Workflow de PR: `terraform fmt`/`validate`/`plan` | devops, infra | 3 |
| [#41](https://github.com/sebastian0023/FriendsFinders/issues/41) | Configurar protección de ramas `main` y `develop` | devops | 1 |
| [#42](https://github.com/sebastian0023/FriendsFinders/issues/42) | Plantilla de PR y de issues | docs | 1 |
| [#43](https://github.com/sebastian0023/FriendsFinders/issues/43) | Presupuesto y alarma de costos en AWS | infra | 2 |

### M6 — Cierre

| # | Título | Etiquetas | Est. |
|---|---|---|---|
| [#44](https://github.com/sebastian0023/FriendsFinders/issues/44) | Alinear `docs/specs` con la implementación (3 tablas, sin Friendships) | docs | 2 |
| [#45](https://github.com/sebastian0023/FriendsFinders/issues/45) | Redactar Wiki de GitHub (presentación del proyecto) | docs | 3 |
| [#46](https://github.com/sebastian0023/FriendsFinders/issues/46) | Generar PDF de la presentación | docs | 1 |
| [#47](https://github.com/sebastian0023/FriendsFinders/issues/47) | Actualizar diagramas (arquitectura, clases, deployment) | docs | 2 |
| [#48](https://github.com/sebastian0023/FriendsFinders/issues/48) | Demo end-to-end con dos usuarios y retrospectiva | docs | 3 |
| [#49](https://github.com/sebastian0023/FriendsFinders/issues/49) | `terraform destroy` posterior a la entrega (control de costos) | infra | 1 |

**Total:** 46 issues · ≈ 135 puntos de estimación.

---

## 13. Entregables

| Entregable | Formato | Destino |
|---|---|---|
| Presentación del proyecto | **PDF** | Entrega del curso |
| Presentación del proyecto | **Markdown (MD)** | Wiki de GitHub (`Home.md`) |
| Plan de proyecto | **GitHub Project Board** | Pestaña *Projects* del repositorio, con issues vinculados |

---

*Documento generado a partir del estado del repositorio `FriendsFinders` (rama `develop`). Los elementos marcados como "propuesta" (Dockerfile, pruebas, pasos extra de CI, fechas) aún no existen en el repositorio.*
