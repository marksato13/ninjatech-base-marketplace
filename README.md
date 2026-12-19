# Tipo G · Marketplace y plataforma entre pares

Repositorio **base** de NinjaTech. Se clona para arrancar un proyecto de cliente
de este tipo, en vez de empezar de cero.

**Finalidad:** Conectar oferta y demanda, gestionar pagos retenidos y reputacion.

---

## Cuando NO usar esto

Casi siempre, y por una razon de negocio antes que tecnica: no tiene valor hasta que hay masa critica a los dos lados. Construir el software es la parte facil.

El arbol de decision completo, para clasificar lo que pide un cliente en treinta
segundos:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/README.md

---

## Arquitectura

Monorepo con dos aplicaciones + tiempo real + pagos divididos.

| | |
|---|---|
| **Stack** | Monorepo. WebSocket. Pasarela con pagos divididos y retencion. |
| **Base de datos** | PostgreSQL + Redis + extension geoespacial si hay mapas. |

Detalle completo del tipo G:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/

---

## Reglas de oro

- Monorepo, para compartir sistema de diseno y validaciones entre las dos apps sin duplicar codigo.
- Si se duplican las validaciones se desincronizan, y el dia que un vendedor publique algo que el comprador no puede ver, no hay forma de depurarlo.
- El dinero retenido NO es tuyo. Equivocarse ahi es un problema legal, no un fallo de programa.

---

## Extras propios de este tipo

| Extra | Por que |
|---|---|
| **Pagos divididos con retencion** | La pasarela reparte entre plataforma y vendedor, y retiene hasta que se cumple la entrega. |
| **Sistema de confianza** | Resenas, verificacion y disputas. |
| **Tiempo real** | Estados de transaccion visibles a los dos lados al instante. |

---

## Estructura

Cada carpeta lleva su propio `LEEME.md` explicando que va dentro.

```
apps/comprador               Una experiencia completa.
apps/vendedor                La otra. Mismos datos, vista distinta.
packages/ui                  Sistema de diseno compartido por las dos apps.
packages/schemas             Validaciones compartidas. Si se duplican, se desincronizan.
modules/matching             Como se cruza oferta con demanda.
modules/escrow-payments      Retencion y liberacion de fondos. La parte legalmente delicada.
modules/reputacion           Resenas, verificacion de identidad, resolucion de disputas. Sin esto nadie transacciona.
realtime                     WebSocket: estado en vivo de la transaccion a los dos lados.
services                     Capa de API aislada.
utils                        Moneda, geolocalizacion, comisiones.

docs/                        Arquitectura, base de datos e instalacion
tests/                       Unitarias, integracion y extremo a extremo
.github/workflows/           CI
```

---

## Lo que lleva esto sin excepcion

Sea cual sea el tipo, aplican las capas base y la ingenieria transversal:

| | |
|---|---|
| Capas base | https://github.com/marksato13/ninjatech-arquitectura/blob/main/03-CAPAS-BASE.md |
| Ingenieria transversal | https://github.com/marksato13/ninjatech-arquitectura/blob/main/04-INGENIERIA-TRANSVERSAL.md |
| Estandares y sus fuentes | https://github.com/marksato13/ninjatech-arquitectura/blob/main/01-ESTANDARES.md |

Tres que se olvidan siempre y cuestan caro:

- **Estados vacio, cargando y error** en toda vista que muestre datos. Disenar
  solo el caso ideal lleno de datos produce una pantalla que se ve bien en
  captura y falla el primer dia real.
- **El dinero nunca en coma flotante.** DECIMAL exacto o centimos enteros.
- **Las fechas en UTC** en la base, convertidas a America/Lima solo al mostrar.

---

## Estado

**Base recien creada.** Estructura y documentacion, sin codigo todavia.

El sistema de diseno compartido (tokens y componentes) vive en la Forja:
https://github.com/marksato13/ninjatech-forja