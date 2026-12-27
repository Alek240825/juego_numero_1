# TRD — Juego número 1 (especificaciones técnicas)

**Fecha:** 27 de diciembre de 2026
**Autor:** Luis Alejandro Galicia Novoa
**Estado:** documentación, sin código todavía.

---

## 1. Alcance de este documento

Este TRD cubre **solo la base técnica**: motor, entrega, arte conceptual, animación y
cinemáticas. Son las decisiones que ya se habían validado en un proyecto anterior
(`diana_jaimes`) y que sirven igual sin importar qué juego se construya encima.

**Lo que este documento NO define** (todavía no hay nada decidido): género, mecánicas,
narrativa, personajes, número de niveles, público objetivo final. Eso se documenta
aparte, en un diseño de juego, una vez se valide el estilo que se quiere hacer. Hasta
entonces, cualquier ejemplo de este documento es solo ilustrativo.

## 2. Motor y entrega

- **Motor:** Godot 4 (GDScript), proyecto 2D.
- **Entrega:** por defecto, el mismo criterio liviano del proyecto anterior — exportar
  un `.apk` e instalarlo directo en Android (activando «orígenes desconocidos» una vez),
  sin pasar por Google Play: sin ficha de tienda, sin revisión, sin cuenta de
  desarrollador. Esto encaja mientras el juego sea para un público acotado (uno mismo,
  unas pocas personas).
- **A revisar en cuanto se defina el alcance:** si el juego termina siendo para un
  público más amplio, esta decisión de entrega hay que replantearla (Google Play,
  itch.io, web/HTML5 de Godot, etc. tienen cada uno su propio costo y proceso).
- Sin plan de iOS por ahora: exigiría un Mac y una cuenta de Apple Developer de pago, y
  no hay necesidad identificada de cubrir esa plataforma.

## 3. Arte conceptual — ComfyUI (Comfy API) + Flux

### 3.1 Por qué ComfyUI y no Gemini

Gemini (Nano Banana) deja una marca de agua visible (ícono de estrellas) y otra
invisible (SynthID) incrustada en el propio archivo — no se puede quitar recortando la
imagen, es intrínseca al generador de Google. ComfyUI es de código abierto y no mete
ninguna marca de ningún proveedor.

### 3.2 Dónde corre

El equipo no tiene GPU dedicada (gráficos integrados Intel UHD, sin VRAM propia), así
que ComfyUI Desktop local no es viable. Se usa **[Comfy API](https://comfy.org/platform/comfy-api/)**
(la nube de ComfyUI, pago por hora de GPU).

### 3.3 Qué modelo de Flux usar — depende de si el juego se publica o no

| Si el juego... | Modelo | Por qué |
|---|---|---|
| sigue siendo personal, nunca se vende ni se publica | **Flux.1 dev** (Black Forest Labs) | Mejor calidad; sin restricción de licencia comercial porque no hay uso comercial |
| se llega a publicar o monetizar de cualquier forma | **Flux.1 schnell** (Apache 2.0) o pagar licencia de Flux dev | Flux dev por defecto no permite uso comercial sin licencia aparte — mismo criterio que `ADR-025` de NEUS-ACADEMY |

Por defecto, mientras no haya decisión de publicar nada: **Flux dev**.

### 3.4 Presupuesto y runbook

- Tier recomendado para imágenes fijas: `RTX PRO 6000 MIG (48 GB)` — de sobra para Flux
  dev, sin pagar un tier más caro. Confirmar el precio vigente antes de generar (cambia).
- **Presupuesto: a definir una vez se sepa cuántos personajes y escenas necesita el
  juego** (en `diana_jaimes` el tope era 5 USD para 2 personajes; este juego puede
  necesitar más o menos, no se fija un número todavía).
- Runbook de seguridad (igual en todos los proyectos que usan Comfy API): escribir todos
  los prompts antes de encender la GPU, generar toda la tanda de una sola sentada,
  descargar y confirmar que las imágenes están completas, y **apagar/cancelar de
  inmediato** — nunca dejar la instancia encendida «por si acaso».
- **Consistencia entre generaciones:** Flux (o cualquier generador de imágenes actual)
  no mantiene un personaje idéntico entre generaciones distintas (cambia proporciones,
  ropa, ángulo). Si el juego necesita más de una pose de referencia del mismo personaje,
  ComfyUI ofrece dos herramientas para esto — útiles solo si hace falta:
  - **ControlNet**: da una pose de referencia y genera al mismo personaje en esa pose.
  - **IP-Adapter / LoRA de personaje**: entrena un modelo chico con las imágenes ya
    generadas para que el personaje se mantenga igual entre generaciones siguientes.

## 4. Animación de personajes — recorte y huesos, no fotogramas ni video

En vez de dibujar o generar cada fotograma de una animación (caminar, saltar), se
**recorta la ilustración ya generada en partes** (torso, brazo, antebrazo, pierna,
muslo, cabeza — unas 8 a 12 piezas según el personaje) en un editor de imágenes, y se
arma un esqueleto 2D que mueve esas piezas como marionetas.

Dos caminos, ambos gratis:

- **Bone2D / Skeleton2D de Godot** — nativo del motor, una herramienta menos que
  aprender por fuera. Probar primero con esto.
- **DragonBones** (gratis, de código abierto, hecho justo para esto) — más cómodo para
  animar, pero es un programa más que instalar y exportar a un formato que Godot lea.
  Pasar a esto solo si Bone2D se siente muy limitado.

## 5. Cinemáticas — dentro del motor, no video generado por IA

Cualquier cinemática (intro, transiciones, cierre) se construye **dentro de Godot**,
reutilizando las mismas piezas recortadas de los personajes: tweens, fundidos, brillos
de pantalla — animación 2D con las mismas herramientas que se usan para el resto del
juego. Nunca un video generado o pre-renderizado aparte.

Esto resuelve de entrada la pregunta de «¿son videos o son imágenes?»: todo el arte son
**imágenes fijas generadas con ComfyUI/Flux, recortadas y animadas por huesos dentro del
propio juego** — ni video pregrabado ni fotogramas dibujados uno por uno.

## 6. Lo que falta decidir (fuera del alcance de este documento)

- Género, mecánicas y narrativa del juego.
- Personajes: cuántos, quiénes, cuántas poses de referencia necesita cada uno.
- Público objetivo final y, por lo tanto, el canal de entrega definitivo (ver §2).
- Presupuesto final del arte conceptual (depende directamente de lo anterior).
- Música y sonido: sin decidir, no bloquea esta base técnica.

## Versionado

| Versión | Fecha | Cambios | Autor |
|---|---|---|---|
| 1.0 | 2026-12-27 | Primera versión: motor y entrega, arte conceptual (ComfyUI + Flux), animación por recorte y huesos, cinemáticas en motor — todo heredado y generalizado de `diana_jaimes`, sin narrativa ni género todavía | Luis Alejandro Galicia Novoa |
