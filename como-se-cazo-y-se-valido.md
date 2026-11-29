# Cómo se cazaron y se validaron Trusa 3R y Sostegno Pronto

Esto no es teoría: es el proceso real, con las fechas y los números tal como quedaron registrados
el día que pasó. Los dos productos siguen el mismo método, el que enseña el **Recurso 01** de esta
biblioteca (Analizador de Productos) y el **Recurso 02** (Validador Lanzamiento Internacional).

---

## 1. Cómo se buscó (caza)

### La vara que no se negocia

Un competidor no se guarda como candidato a modelar si no tiene **15 o más anuncios de la MISMA
oferta, corriendo 7 días o más**. No 3, no 5, no 14. Y nunca se cuenta un anuncio suelto como
oferta: se agrupa por la landing a la que manda el clic, no por el título del creativo — un mismo
anunciante bueno le pone un título distinto a cada anuncio apuntando siempre al mismo checkout.

### Trusa 3R — de dónde salió

Se encontró **Therapy Toolkit / ABA Tools** (`ptp.abatools.pro/it`), un kit de fichas terapéuticas
para psicólogos infantiles, vendido a 37 € en Italia.

- Cargando las 167 tarjetas de su página en la Ads Library y separando por destino de la landing
  (no por título), quedaron **107 anuncios del Kit con 8 o más días corriendo**, todos en video
  vertical de 39 a 49 segundos, con un único texto principal repetido en los 107.
- El mismo operador ya tenía **18 anuncios en inglés corriendo en Rumania**, sin traducir, 15 días
  — es decir, ya pagaba por ese país sin haber hecho el trabajo de localizarlo.
- En rumano, buscando el producto directo (no la marca del competidor), **0 competidores**: la
  oferta nunca existió en ese idioma.
- Esa combinación — demanda probada en un país vecino + cero competencia en el idioma de
  destino + el operador dejando trabajo sin hacer — es la señal más fuerte que hay.

### Sostegno Pronto — de dónde salió

Se cazó y se modeló **el mismo día** (13 de septiembre). El hallazgo fue **MindBookpro**
(`mindbookpro.com/docenti/`), un kit de material para docentes de apoyo italianos a 27 €.

- En el ángulo específico (BES / DSA / CAA / sostegno), MindBookpro tenía **9 de 14 anuncios con
  8 o más días** — pasaba la vara, aunque ajustado.
- Para confirmar que el nicho entero no era un espejismo de un solo anunciante, se midió el
  mercado adyacente: **Therapy Toolkit con 175 anuncios** y **Teach Ready con 43 (17 con 8+
  días)**, los dos vendiendo material a docentes italianos con el mismo tipo de oferta.
- Tamaño del mercado verificado antes de avanzar: **246.000 docentes de apoyo** en Italia y
  **377.000 alumnos** con discapacidad certificada, subiendo un 5 % interanual.
- Un dato que cerró la decisión: el BES y el DSA están atados a una ley (el PEI y el PDP son
  obligatorios por norma). Un producto atado a una obligación legal local es un foso — el
  comprador no tiene alternativa de no necesitarlo.

### El error que hay que evitar (y cómo se corrigió)

Al medir Therapy Toolkit la primera vez se contaron ~170 anuncios en Italia como una sola oferta.
Estaba bien — iban todos a la misma landing — pero el mismo método aplicado sin cuidado a Rumania
dio **42 anuncios**, y eran **18**. Los otros 24 eran de **tres ofertas distintas** del mismo
catálogo (ABA Tools vende más de un producto). La lección: **contar siempre por destino del clic,
nunca por el total de la página** — una página grande casi siempre es un catálogo, no una sola
oferta corriendo fuerte.

---

## 2. Cómo se validó

Encontrar el hueco no alcanza. Lo que decide si el producto se queda en el catálogo es lo que pasa
en los primeros días de campaña real, con plata propia.

### La escalera de validación

1. **ABO de testeo.** Un conjunto por creativo, presupuesto chico por día, nunca se empieza más
   arriba. Se mira **un solo número**: si **en un mismo día** el producto hace **2 ventas o más**
   con **ROAS arriba de 2 a 2,5**.
2. **Si lo cumple, pasa a CBO Pocket** (pre-escala): se arma una campaña nueva con los 2-3
   creativos que mejor midieron, presupuesto moderado, y se mira si **sostiene** el volumen —
   no si lo repite una vez más.
3. **Recién si el Pocket sostiene**, se pasa a escalado real (Cost Cap o Bid Cap). Nunca se salta
   un escalón: un ganador de ABO que no sostiene en Pocket casi siempre era ruido de muestra
   chica, no un producto malo — se vuelve a probar con otro ángulo, no se fuerza el mismo.

### Trusa 3R — los números del día 1

Lanzada el 12 de septiembre con una landing calcada en estructura de la del competidor,
traducida al rumano, y una campaña ABO de 6 creativos, USD 5/día cada uno.

- **Primer día: ROAS 5,19.**
- El creativo **AD1 "Gata cu improvizatul"** (modelado directo del ángulo ganador del
  competidor) hizo **ROAS 8,81** él solo.
- A partir de ahí entró en la escalera: Cost Cap primero, después Bid Cap de un solo tope
  puesto en el precio del ticket (17 USD) — la estructura que terminó rindiendo mejor que la
  escalera de 7 escalones que se usaba antes.

### Sostegno Pronto — los números del día 1

Lanzada el 14 de septiembre (con la campaña "en guardia" hasta que el checkout dejó de mostrar
precio $0 — nunca se prende con el cobro roto, aunque el resto esté listo).

- En su mejor día de Pocket: **ROAS 9,76**, 8 ventas.
- Subió a Bid Cap de un solo tope (14 USD, el precio del producto). Su mejor día ahí: **36
  ventas, ROAS 2,49**.
- Acumulado de 4 días en esa fase: **1.012 USD gastados, 89 ventas, +876 USD de ganancia neta.**

### Qué hace que una validación sea real y no un espejismo

- **Un solo día bueno no es un ganador.** Por eso la vara pide sostener, no un pico.
- **El CTR alto no alcanza si el checkout está roto.** Un creativo con buen clic y mal ROAS casi
  siempre tiene el problema después del clic, no en el anuncio — apagar el creativo ahí no
  arregla nada.
- **La atribución de Meta llega atrasada.** Antes de cortar algo por "gastó X sin vender", se
  revisa si hubo ventas recientes en la plataforma de cobro real (no solo en el Administrador de
  anuncios), porque Meta puede tardar horas en reportarlas.

---

Este documento y los creativos que lo acompañan son el **Recurso 04** de la biblioteca: los dos
casos abiertos de punta a punta, tal como se cazaron, se armaron y se escalaron.
