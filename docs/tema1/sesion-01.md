<a id="ud1-s1"></a>

# 🌍 Concepto de sostenibilidad y marcos internacionales _(RA1.a)_

> **RA 1.a:** Describir el **concepto de sostenibilidad** y los **marcos internacionales** asociados al desarrollo sostenible.

---

## Objetivos de aprendizaje
- Presentar la **definición aceptada** de desarrollo sostenible y aclarar su relación con el concepto de **sostenibilidad**.
- Comprender las **tres dimensiones** de la sostenibilidad: ambiental, social y económica.
- Conocer los **marcos internacionales** de referencia: **Agenda 2030 y ODS**, **Acuerdo de París**, **Marco de Sendai** y **Agenda de Addis Abeba**.
- Vincular los marcos con **decisiones habituales en el sector TIC**.

---

## 1. Definiciones fundamentales

### 1.1 Desarrollo sostenible (definición clásica)
> *«Satisfacer las necesidades del presente sin comprometer la capacidad de las futuras generaciones para satisfacer sus propias necesidades»* (Informe Brundtland, 1987).

### 1.2 Sostenibilidad
La **sostenibilidad** es el **estado u objetivo** hacia el que se orientan las decisiones para asegurar la **viabilidad a largo plazo** de un sistema (organización, servicio, comunidad), manteniendo un equilibrio entre tres dimensiones interdependientes:

- **Social (S):** bienestar, derechos, igualdad, accesibilidad y seguridad de las personas.
- **Ambiental (A):** uso responsable de recursos, emisiones, residuos y protección de ecosistemas.
- **Económica (E):** viabilidad financiera, eficiencia de costes e inversión responsable.

```mermaid
flowchart LR
  Sost[Sostenibilidad] --> S(Social)
  Sost --> A(Ambiental)
  Sost --> E(Económico)
```

!!! note "Relación entre ambos conceptos"
    - **Desarrollo sostenible** describe el **proceso y los criterios** para avanzar.  
    - **Sostenibilidad** nombra el **equilibrio** que se desea alcanzar entre S–A–E.

---

## 2. Dimensiones y ejemplos en el ámbito TIC

| Dimensión | Qué abarca | Ejemplos en TIC |
|---|---|---|
| **Ambiental** | Energía, emisiones, agua, residuos (RAEE) | Optimización de código; elección de regiones *cloud* con alta proporción de renovables; reutilización de equipos |
| **Social** | Accesibilidad, privacidad, igualdad, salud y seguridad | Sitios web conformes con **WCAG 2.1 AA**; privacidad por defecto; diseño inclusivo |
| **Económica** | Coste total de propiedad, resiliencia, productividad | Automatización que reduce consumo; análisis de coste-eficiencia en infraestructura |

---

## 3. ASG (ESG): marco de análisis y medición

**ASG/ESG** es una forma de **clasificar y medir** la sostenibilidad de una organización en **tres pilares**:

- **A**mbiental (E): cómo impacta en el planeta.
- **S**ocial (S): cómo trata a las personas.
- **G**obernanza (G): cómo toma decisiones y cumple las reglas.

Se usa para **fijar objetivos**, **definir indicadores**, **comparar** empresas y **rendir cuentas** a clientes, administración e inversores.

---

### 3.1 Qué evalúa cada pilar en TIC

| Pilar | Qué evalúa | Ejemplos en un servicio TIC |
|---|---|---|
| **Ambiental (E)** | Consumo de energía, emisiones, agua, residuos | Energía de servidores y redes, elección de región *cloud* con renovables, gestión de RAEE |
| **Social (S)** | Condiciones laborales, igualdad, **accesibilidad**, privacidad y seguridad de usuarios | Web conforme a **WCAG 2.1 AA**, protección de datos por defecto, usabilidad y soporte |
| **Gobernanza (G)** | Cumplimiento legal, ética, transparencia, gestión de riesgos | Políticas de seguridad, control de cambios, auditorías, ética de IA, contratación responsable |

!!! note "Qué **no** es ASG"
    No es filantropía ni marketing. Son **criterios verificables** sobre cómo se gestiona el impacto y el riesgo.

---

### 3.2 Indicador, métrica, KPI y objetivo: diferencias

- **Métrica:** dato cuantitativo simple. Ej.: kWh/mes del servicio.
- **Indicador:** métrica **definida con contexto** (unidad, alcance, fuente). Ej.: *kWh por 1.000 solicitudes*.
- **KPI:** indicador **clave** para la decisión. Tiene **línea base** y **objetivo**.  
- **Objetivo (target):** valor que se quiere alcanzar en una **fecha**. Ej.: *≤ 0,60 kWh/1.000 solicitudes antes de junio*.

!!! info "Campos de un KPI: qué significa cada uno"
    - **Línea base**: valor **medido** en un periodo de referencia (p. ej., septiembre). Sirve como **punto de partida** para comparar la mejora.
    - **Objetivo (target)**: valor que se quiere **alcanzar** con un **comparador** (≤, ≥, =) y una **fecha**. Debe ser realista y medible.
    - **Alcance**: **qué incluye y qué excluye** el indicador (sistemas, entornos, regiones, servicios). Asegura comparaciones coherentes.
    - **Fuente**: **origen de los datos** usados (herramientas, proveedores, logs). Debe poder **auditarse**.
    - **Frecuencia**: cada cuánto se **calcula y revisa** (mensual, trimestral…).
    - **Fórmula y unidad**: cómo se **calcula** exactamente y en **qué unidades** se expresa (garantiza reproducibilidad).

!!! example "Cómo se redacta un KPI completo"
    **Propósito:** medir la eficiencia energética del servicio por volumen de tráfico para decidir mejoras y verificar el progreso.
    
    **Nombre:** kWh por 1.000 solicitudes  
    **Definición:** energía total consumida por la infraestructura que atiende el tráfico, normalizada por 1.000 peticiones.  
    **Línea base:** 0,85 (septiembre) · **Objetivo:** ≤ 0,60 (junio) · **Frecuencia:** mensual  
    **Alcance:** backend de producción · **Fuente:** proveedor *cloud* + logs

---

### 3.3 Ejemplos de indicadores útiles en servicios TIC

| Pilar | Indicador | Definición | Fórmula (ejemplo) | Fuente de datos |
|---|---|---|---|---|
| Ambiental | **kWh por 1.000 solicitudes** | Energía consumida por tráfico servido | `(kWh del mes / nº de solicitudes) * 1000` | Facturas/proveedor *cloud* + analítica del servicio |
| Ambiental | **% energía renovable** | Proporción de electricidad renovable usada | `kWh renovable / kWh total * 100` | Certificados/claims del proveedor |
| Social | **% pantallas conformes WCAG AA** | Accesibilidad de interfaces | `pantallas AA / pantallas evaluadas * 100` | Auditoría de accesibilidad |
| Social | **Incidentes de privacidad/mes** | Brechas o tratamientos indebidos | `nº incidentes` | Registro de incidentes / DPO |
| Gobernanza | **MTTR de incidentes de seguridad** | Tiempo medio de resolución | `suma tiempos de resolución / nº incidentes` | Sistema de tickets |
| Gobernanza | **Proveedores con cláusulas ASG** | Contratación responsable | `proveedores con cláusulas / total * 100` | Compras/Contratación |

---

## 4. Marcos internacionales de referencia

Los **marcos internacionales** proporcionan un **lenguaje común** y una **dirección** para alinear políticas y proyectos con el desarrollo sostenible. No son leyes, pero orientan objetivos, prioridades y la forma de comunicar avances.

<div class="tabs-colored" markdown>

=== "Agenda 2030 y ODS"

<iframe width="560" height="315" src="https://www.youtube.com/embed/r5v7Klr7cNs?si=bB0wyW2S9shjx5k4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Qué es.** La **Agenda 2030** establece **17 Objetivos de Desarrollo Sostenible (ODS)** con **metas** e **indicadores**. Sirve para planificar proyectos y rendir cuentas de forma comparable.

**Propósito.** Guiar a países, organizaciones y centros educativos hacia metas medibles de bienestar social, protección ambiental y prosperidad.



**Cómo se usa.**

- Seleccionar **ODS prioritarios** para el proyecto.
- Elegir **metas** concretas y **indicadores** asociados.
- Definir **línea base** y **objetivos** (con fecha).

**ODS con conexión frecuente a TIC.** 7 (energía), 9 (industria/innovación), 10 (desigualdades), 12 (consumo responsable), 13 (clima), 16 (instituciones), 17 (alianzas).

| ODS | Enfoque | Aplicación típica en TIC | Indicador orientativo |
|---|---|---|---|
| **7** | Energía asequible y no contaminante | Elegir *cloud* con renovables; optimizar consumo | % energía renovable; kWh/1.000 solicitudes |
| **9** | Innovación e infraestructura | Automatización y monitorización de eficiencia | % servicios con monitorización energética |
| **10** | Reducción de desigualdades | Accesibilidad y diseño inclusivo | % pantallas conformes **WCAG 2.1 AA** |
| **12** | Producción y consumo responsables | Reducir datos servidos; reutilizar equipos | MB por usuario/semana; % equipos reacondicionados |
| **13** | Acción por el clima | Estimar y disminuir emisiones del servicio | tCO₂e/mes; plan de reducción publicado |
| **16** | Instituciones sólidas | Privacidad por defecto; trazabilidad | Incidentes de privacidad/mes; % cambios auditados |
| **17** | Alianzas | Contratación con cláusulas ASG; proyectos conjuntos | % proveedores con cláusulas ASG |

---

=== "Acuerdo de París"

<iframe width="560" height="315" src="https://www.youtube.com/embed/yE2uZHfwo8Y?si=RtYc5Wu9ZEdfayV6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

**Qué es** Acuerdo internacional (2015) para que el **aumento de la temperatura media del planeta** **no supere los 2 °C** y, **si es posible, se quede en torno a 1,5 °C** respecto a la temperatura que había en la preindustrizalización (1850–1900).  

**Cómo funciona.** Cada país presenta **NDC** (planes nacionales) con acciones de **mitigación** (reducir emisiones), **adaptación** (prepararse ante impactos), **financiación** y **transparencia** (medir y reportar).

**Qué implica para proyectos TIC.**

1. **Medir** el consumo eléctrico del servicio y **convertirlo a emisiones** según el **factor de emisión** de la región.  
2. **Reducir**: eficiencia de software/arquitectura, *autoscaling*, *caching*, elección de regiones *cloud* con **mayor uso de renovables**.  
3. **Fijar objetivos** con fecha y **hacer seguimiento** periódico.

**Indicadores mínimos.**

- **kWh/1.000 solicitudes** (eficiencia energética).  
- **% de energía renovable** utilizada por la infraestructura.  
- **tCO₂e** mensuales por **alcance**.

**Alcances**

- **Alcance 1:** emisiones **directas** (combustión propia).  
- **Alcance 2:** electricidad y calor **comprados** (clave en servicios *cloud*).  
- **Alcance 3:** **cadena de valor** (proveedores, fabricación/fin de vida de equipos, uso por clientes).

**Cálculo de emisiones (ejemplo).**  
Si el servicio consume **12.000 kWh/mes** y la región tiene **0,25 kg CO₂e/kWh**:  
`kg CO₂e = 12.000 × 0,25 = 3.000` → **tCO₂e = 3,0**

---

=== "Marco de Sendai"
**Qué es.** Marco para la **reducción del riesgo de desastres** y el aumento de la **resiliencia**.

**Propósito.** Disminuir pérdidas humanas, económicas y ambientales causadas por desastres y fallos graves.

**Aplicación en TIC.**

- **Continuidad de negocio**: definir **RTO** (tiempo objetivo de recuperación) y **RPO** (punto objetivo de recuperación).
- Redundancia geográfica, copias de seguridad, pruebas de recuperación.
- Gestión de riesgos y **simulacros** periódicos.

**Indicadores útiles.**

- % restauraciones de *backup* **exitosas** en pruebas.
- Tiempo medio hasta recuperar servicio (**RTO real**).
- Nº de simulacros de continuidad realizados por curso/semestre.

---

=== "Agenda de Addis Abeba"
**Qué es.** Agenda sobre **financiación para el desarrollo** y movilización de recursos.

**Propósito.** Alinear inversión pública y privada con objetivos de desarrollo sostenible.

**Aplicación en TIC.**

- **Compras y contratación responsables**: introducir **criterios ASG** y verificación de proveedores.
- Evaluar el **ciclo de vida** de equipos y servicios contratados.
- Publicar criterios y resultados de contratación de forma transparente.

**Indicadores útiles.**

- % de contratos con **cláusulas ASG**.
- % de proveedores evaluados con evidencia (certificados, informes).
- % del gasto TIC vinculado a productos/servicios con **ecoetiquetas** o garantías de eficiencia.

</div>

!!! note "Marcos, estándares y normas"
    - **Marcos** (ODS, París, Sendai, Addis): fijan **dirección** y **lenguaje común**.  
    - **Estándares** (GRI, SASB, ESRS/CSRD, TCFD): indican **cómo medir y reportar** de forma comparable.  
    - **Normas y leyes**: establecen **obligaciones** y **sanciones**. En esta unidad se introducen los marcos; los estándares y normativa se ampliarán más adelante.

---

### Cuadro comparativo rápido

| Marco | Objeto | Ámbito | ¿Qué pide en la práctica? | Uso típico en TIC |
|---|---|---|---|---|
| **Agenda 2030/ODS** | Metas globales de sostenibilidad | Internacional | Elegir ODS, metas e indicadores; planificar y reportar | Encajar proyectos en ODS 7/9/10/12/13/16/17 |
| **Acuerdo de París** | Acción climática (mitigación/adaptación) | Internacional (NDC nacionales) | Medir y reducir consumo/ emisiones; energía renovable | Eficiencia, elección de regiones *cloud*, cálculo tCO₂e |
| **Marco de Sendai** | Reducción del riesgo y resiliencia | Internacional (aplicación local) | Planes de continuidad, RTO/RPO, simulacros | *Backups*, redundancia, pruebas de recuperación |
| **Agenda de Addis Abeba** | Financiación y compras responsables | Internacional | Criterios ASG en contratación; trazabilidad | Proveedores con cláusulas ASG; evidencias en compras |

---

## Actividad

**Objetivo.** Aterrizar los marcos vistos en **una tabla simple** para un caso TIC.

**Instrucciones.** Piensa en un servicio TIC (p. ej., web del centro) y escribe **3 medidas** de mejora.  
Para cada medida, marca el **pilar** (S/A/E), el **marco principal** (ODS / París / Sendai / Addis) y define **un indicador** con su **unidad**.

> *Ejemplo de medida:* “Comprimir imágenes y activar caché” → Pilar: A · Marco: ODS · Indicador: “MB por usuario/semana”.

| Medida concreta | Pilar (S/A/E) | Marco (ODS / París / Sendai / Addis) | Indicador (nombre) | Unidad |
|---|---|---|---|---|
| *Ej.: Comprimir imágenes y caché* | *A* | *ODS* | *MB por usuario* | *MB/usuario/semana* |
| | | | | |
| | | | | |
| | | | | |


