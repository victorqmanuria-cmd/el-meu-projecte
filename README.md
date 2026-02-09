Pràctica 1: Portfoli Accessible amb Astro



1. Origen dels recursos gràfics

Imatges de projectes

Les imatges utilitzades per il·lustrar els projectes s'han obtingut de les següents fonts externes:

Imatge Xarxes Socials: Obtinguda de Coreixample.

Imatge IA: Obtinguda de Genetec.

Totes s'han desat a la carpeta src/assets per aprofitar l'optimització automàtica d'Astro.

Icones i Logotips

Les icones utilitzades per representar l'stack tecnològic (HTML, CSS, JavaScript, Figma) i altres elements d'interfície s'han obtingut de bancs de recursos gratuïts com Flaticon.

2. Decisions d'Accessibilitat (Textos Alternatius)

Per als atributs alt de les imatges, he seguit el criteri de descriure la informació visual rellevant sense ser redundant:

Imatge del projecte: Com que aporta context visual sobre el tipus d'aplicació (Dashboard, Mòbil), he descrit el contingut de la pantalla i l'entorn.

Logotips de tecnologies: He utilitzat descripcions clares com "Logotip de HTML5" o "Logotip de Figma" perquè els lectors de pantalla identifiquin clarament de quina tecnologia es tracta.



3. HTML Semàntic

S'ha reestructurat el codi per evitar l'ús excessiu de `<div>` i millorar l'estructura del document:

He utilitzat el `<header>`, `<main>` i `<footer>` per definir les àrees principals del Layout.

He utilitzat el  `<section>` per separar els blocs de contingut (Hero, Projectes, Escrits).

Cada targeta de projecte s'ha embolicat en un `<article>`.

Jerarquia d'encapçalaments lògica: `<h1>` (títol principal) -> `<h2>` (seccions) -> `<h3>` (títols de projectes).



4. Tecnologia

Astro Image Component: Per a la gestió eficient d'imatges responsive i optimització automàtica a WebP.

Import.meta.glob: Per carregar dinàmicament les rutes d'imatges definides al JSON sense haver d'importar-les una a una manualment al codi.