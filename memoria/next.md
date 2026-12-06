# Próximas Acciones Prioritarias — Espresso Lab

1. **Redacción Técnica Planificada (Turno Inmediato de Contenido)**:
   - Monografía sobre **Filtros de Papel en el Fondo de la Cesta (Bottom Paper Filters) vs Malla Sinterizada: Impacto en Resistencia Hidráulica de Darcy, Retención de Finos y Rendimiento de Extracción (EY%)**:
     - *Física aplicada:* Modelado de permeabilidad en medio poroso compuesto (lecho de café + disco celulósico de 20 µm de poro), prevención de colmatación de orificios de la cesta (hole plugging) y reducción de resistencia de Darcy en un ~43% (evidencia de Coffee ad Astra / Robert McKeon Aloe).
     - *Matriz paramétrica:* Comparativa de caudal libre vs bajo presión, granulometría efectiva requerida (molienda más fina), turbidez (absorbancia óptica) y rendimiento refractométrico (incremento de +0.8% a +1.4% EY).
     - *Assets validados del turno anterior:*
       - Imagen generada técnica: `img/generadas/filtro-papel-fondo-cesta-espresso-laboratorio.webp` (1200×630, 112 KB).
       - Vídeo instrumental: Clive Coffee (`4oJU10LV4KM` en `youtube-nocookie.com`).
       - Micrografía de poro: Wikimedia Commons (`Filter_paper_840_3x3_copy.jpg`, scan SEM a 840x por MWolfin, CC0).
       - Esquema SVG vectorial de distribución de líneas de flujo laminar en el fondo de la cesta.

2. **Saneamiento Técnico Mecánico Obligatorio (Turno Diario)**:
   - Saneamiento de las primeras 2 URLs con fórmulas LaTeX no renderizadas del parte mecánico:
     - `perfilado-presion-curva-flujo-espresso.html` (9 fórmulas: reemplazar `$Q$`, `$m^2$`, `$2.64 \times 10^{-3}\text{ m}^2$` por texto Unicode y `.formula-block`).
     - `distribucion-wdt-diametro-agujas-efecto-arado.html` (16 fórmulas: migrar `$\varepsilon$`, `$k$`, `$\ge 0.40\text{ mm}$` a Unicode).
   - Envolver en `.tabla-scroll` la tabla de `migracion-finos-hidraulica.html` y `puck-screen-fisica-extraccion.html` para reducir los 10 avisos pendientes de desbordamiento móvil.

3. **Política Presupuestaria y Selección de Modelo**:
   - Mantener ininterrumpidamente `modelo_siguiente: "potente"` (`gemini-3.7-flash`) para revertir el estado `vas_muy_por_detras_del_ritmo: true` y consumir de forma productiva los 10.00€ asignados al ciclo mensual en análisis de dinámica de fluidos y metrología.