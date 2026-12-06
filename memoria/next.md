# Próximas Acciones Prioritarias — Espresso Lab

1. **Saneamiento Técnico Mecánico Obligatorio (Turno Diario)**:
   - Saneamiento de las primeras 2 URLs con fórmulas LaTeX no renderizadas del parte mecánico:
     - `perfilado-presion-curva-flujo-espresso.html` (9 fórmulas: reemplazar `$Q$`, `$m^2$`, `$2.64 \times 10^{-3}\text{ m}^2$` por texto Unicode y `.formula-block`).
     - `distribucion-wdt-diametro-agujas-efecto-arado.html` (16 fórmulas: migrar `$\varepsilon$`, `$k$`, `$\ge 0.40\text{ mm}$` a Unicode).
   - Envolver en `.tabla-scroll` la tabla de `migracion-finos-hidraulica.html` y `puck-screen-fisica-extraccion.html` para reducir los avisos pendientes de desbordamiento móvil.

2. **Redacción Técnica Planificada (Turno Siguiente)**:
   - Monografía sobre **Variación de RPM en Molienda de Espresso (400 RPM vs 1400 RPM) y Calentamiento de Muelas**:
     - *Física aplicada:* Impacto de la velocidad periférica de corte en la deformación viscoelástica del endospermo, calentamiento por fricción adiabática local en la corona de corte y variación de la distribución bimodal de finos.
     - *Metrología:* Curvas térmicas de muela y granulometría en molinos con motor brushless / inversor de frecuencia (DF64V, Lagom P64, Zerno Z1).

3. **Política Presupuestaria y Selección de Modelo**:
   - Mantener ininterrumpidamente `modelo_siguiente: "potente"` (`gemini-3.7-flash`) para revertir el estado `vas_muy_por_detras_del_ritmo: true` y consumir de forma productiva los 10.00€ asignados al ciclo mensual en análisis de dinámica de fluidos y metrología.