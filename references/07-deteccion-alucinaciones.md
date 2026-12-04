# SECCIÓN 7: DETECCIÓN DE RIESGO DE ALUCINACIONES

## Propósito

Identificar y señalar fragmentos con riesgo de contener información inventada, distorsionada o no verificable generada por modelos de lenguaje: estadísticas huérfanas, citas inexistentes, leyes o fechas erróneas y saltos causales sin respaldo.

**Advertencia obligatoria cuando se detecten posibles alucinaciones:**
> Este análisis identifica fragmentos con riesgo de alucinación o falta de sustento verificable. La confirmación definitiva debe realizarla el autor contrastando la fuente original en bases de datos oficiales.

---

## 7 Tipos de alucinación a detectar

1. **Estadística exacta sin fuente verificable:** Porcentajes o cifras muy específicas (*"El 68.4% de las empresas en el país..."*, *"Según estudios recientes de la UNESCO..."*) sin autor, año ni documento rastreable.
2. **Cita textual o página inexistente:** Citas entre comillas con número de página atribuida a un artículo cuyo contenido real o paginación no coincide, o cuyo DOI lleva a otro trabajo.
3. **Autor, artículo o libro fantasma (Fabricación bibliográfica):** Referencias con títulos que suenan perfectamente adaptados al tema de la tesis (casi idénticos a las variables del usuario), combinados con apellidos comunes y revistas reales, pero que no existen en ninguna base indexada.
4. **Fecha, ley o dato normativo/histórico alterado:** Mencionar un número de ley, decreto, reglamento o hito histórico cuyo año o artículo no corresponde con la legislación real del país estudiado.
5. **Afirmación causal o consenso falso sin evidencia:** Oraciones como *"Está ampliamente demostrado por la ciencia que X elimina Y"* o *"Todos los expertos coinciden en que..."* sin ninguna referencia empírica.
6. **Definición conceptual cruzada o tergiversada:** Atribuir a un autor clásico (ej. Vygotsky, Bandura, Ferrajoli, Chiavenato) conceptos o dimensiones modernas que no pertenecen a su obra original.
7. **Resultado propio inflado o incoherente con la muestra:** Afirmar en conclusiones hallazgos estadísticos o generalizaciones nacionales que contradicen el tamaño de muestra (`n`) o el alcance declarados en la metodología.

---

## Semáforo de riesgo de alucinación

- **🟢 Bajo riesgo:** Datos con cita precisa, DOI o enlace verificable y lenguaje académico prudente (*«los datos sugieren», «se observa relación significativa en la muestra»*).
- **🟡 Riesgo moderado:** Cifras o afirmaciones categóricas con referencias vagas (*«según diversos informes institucionales»*) o citas que requieren contraste con el documento primario.
- **🔴 Alto riesgo:** Estadísticas exactas huérfanas, referencias con DOI roto o formato sospechoso, leyes mal numeradas o atribuciones teóricas anacrónicas.

---

> **Nota:** Antes de entregar cualquier respuesta, ejecuta siempre el **Test de Salida Interno** definido en `../SKILL.md`.
