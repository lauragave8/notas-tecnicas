# ¿Qué es realmente un sistema agéntico?

### (y cuándo conviene usar uno)

"Agente" es la palabra de moda en IA, y como toda palabra de moda, se usa para
todo y termina sin significar nada. Este escrito intenta lo contrario: definir
con precisión qué es un sistema agéntico, distinguirlo de cosas que se le
parecen, y —sobre todo— argumentar **cuándo NO necesitas uno**.

---

## 1. Una definición de trabajo

Un **sistema agéntico** es un programa donde un modelo de lenguaje (LLM) **decide
por sí mismo qué pasos tomar** para lograr un objetivo, usando herramientas y
memoria en un bucle:

```
        ┌───────────────────────────────────┐
        ▼                                   │
   percibir ──▶ razonar ──▶ actuar (usar    │
   (contexto)   (LLM)       una herramienta)─┘
                              │
                              ▼
                        ¿objetivo logrado? ── no ─▶ (repetir)
                              │ sí
                              ▼
                         responder
```

Lo que lo hace "agéntico" no es que use un LLM, sino que **el LLM controla el
flujo**: elige qué herramienta usar, evalúa el resultado y decide si sigue. Si el
flujo lo decide tu código y el LLM solo rellena huecos, eso es un *workflow*, no
un agente.

## 2. El espectro de autonomía

No es agente / no-agente; es un gradiente (siguiendo la distinción de Anthropic
entre *workflows* y *agents*):

1. **Prompt simple** — una llamada al LLM, sin herramientas.
2. **Workflow encadenado** — varios pasos LLM orquestados por **tu código** (rutas
   fijas, predecibles).
3. **Agente con herramientas** — el LLM elige herramientas y itera en un bucle.
4. **Multi-agente orquestado** — varios agentes especializados coordinados por un
   orquestador.

A más autonomía, más capacidad **pero también más costo, latencia y riesgo de
error compuesto**. Cada paso probabilístico multiplica la incertidumbre.

## 3. RAG no es un agente (pero puede ser su herramienta)

Un error frecuente: llamar "agente" a un sistema **RAG**
(*Retrieval-Augmented Generation*). RAG es un patrón de **recuperación**:
buscar fragmentos relevantes en una base de conocimiento e inyectarlos como
contexto para que el LLM responda con fundamento. Es poderoso y reduce
alucinación, pero por sí solo **no decide ni actúa** — no es agéntico. Eso sí:
un buen agente suele tener RAG como **una de sus herramientas** (su forma de
"consultar lo que sabe").

## 4. Los componentes que importan

- **Herramientas (tool use / function calling)** — la capacidad de llamar APIs,
  bases de datos o funciones. Sin herramientas, un agente solo habla.
- **Memoria** — de corto plazo (la conversación) y de largo plazo (qué aprendió
  o hizo antes).
- **Planificación / razonamiento** — patrones como **ReAct** (Yao et al., 2022),
  que intercala razonamiento y acción.
- **Orquestación** — para multi-agente: quién hace qué, en qué orden, con qué
  control de errores.

## 5. Determinista antes que probabilista

Mi principio de diseño favorito aplicado aquí: **no todo necesita un agente**.
Un LLM que decide el flujo es flexible, pero también es la opción **más cara,
más lenta y más impredecible**. La regla práctica:

> Usa el camino más determinista que resuelva el problema. Sube en el espectro de
> autonomía **solo** cuando el problema realmente lo exige (entradas abiertas,
> pasos que no se pueden predecir de antemano).

Muchos "agentes" en producción funcionarían mejor —y más barato— como un
workflow con un par de llamadas bien diseñadas. La agencia es una herramienta,
no un trofeo.

## 6. Riesgos y evaluación

Si decides que sí necesitas un agente, evalúalo como tal:

- **Error compuesto** — un agente de 10 pasos con 95% de acierto por paso tiene
  ~60% de éxito total. La longitud del bucle es un riesgo.
- **Costo y latencia** — cada iteración es una llamada al modelo.
- **Alucinación y acciones equivocadas** — un agente con herramientas no solo
  dice cosas falsas: puede *hacer* cosas equivocadas. Acota sus permisos.
- **Observabilidad** — necesitas trazas: qué herramienta llamó, con qué, qué
  devolvió. Sin observabilidad, depurar un agente es imposible.

---

## Cierre

Un sistema agéntico bien usado es transformador; mal usado es un workflow caro y
frágil con disfraz. La pregunta correcta no es "¿cómo construyo un agente?", sino
"**¿este problema necesita uno?**". Empezar por lo simple y determinista, y subir
en autonomía solo cuando se justifica, es lo que separa la ingeniería del hype.

### Referencias

- Anthropic (2024), *Building Effective Agents* — distinción workflows vs. agents.
- Yao et al. (2022), *ReAct: Synergizing Reasoning and Acting in Language Models*.
- Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*.

---

*Escrito por Laura Gallego Vélez — [LinkedIn](https://www.linkedin.com/in/laura-gallego-v%C3%A9lez-445285138/) · [GitHub](https://github.com/lauragave8)*
