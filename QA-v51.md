# V5.1 · Revisión visual

- Las seis secuencias JavaScript del HTML autónomo y los recursos incrustados son idénticos al commit base 07b652f707b279fda8ff43bc2c3a8237f199a1b9. Solo se añade CSS y actualiza la caché de Pages; no cambia el motor ni el guardado.
- Chromium: 320×568, 393×852, 844×390 y 1280×900. Cuatro vistas por tamaño (escuela, combates, legado, ficha), sin desbordamiento horizontal en los tres paneles ni errores JS.
- En 393×852: duelo amistoso por pasos, recarga en mitad del duelo, resultado único; torneo de cuatro plazas hasta campeón; Battle Royale completo, indulto y libertad; registro; exportación e importación JSON, recarga y acceso offline con los tres eventos conservados y guardado válido.
- Se ejecutó la suite histórica V3 contra el motor V5 extraído del HTML, con la importación relativa ajustada en una copia temporal y el fixture de prueba configurado explícitamente como amistoso (V5 tiene letalidad por defecto, no modificada). 21 escenarios de reglas superados. No se declara probado un iPhone físico.
