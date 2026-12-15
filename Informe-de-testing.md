# Informe de testing · Problema 1 (Paso 3)

**Problema 1:** coste de la estancia en un aparcamiento

**Pareja 3 (Paso 3):** Alejandro Gálvez García-Calvo y Roberto Diezma Bravo

**Diseño de casos (Paso 2):** Pareja 2 – Lucas Cano Jiménez y David Utrilla Ortega · `ISO2-2026-GrupoB2.03-Testing-P1.pdf`

**Código probado (Paso 1):** Pareja 1 – Carlos Martínez Cerro y Ana María Gamarra Muñoz · rama `develop`

**Rama de las pruebas:** `hotfix`

## Clases de prueba

| Paquete | Clase de test | Casos del Paso 2 | Tests |
|---|---|---|---|
| dominio | `CalculadoraCosteEachUseTest` | Each use EU1–EU13 | 13 |
| dominio | `CalculadoraCostePairwiseTest` (+ `pairwise_p1.csv`) | Pairwise PW1–PW52 | 52 |
| dominio | `CalculadoraCosteDecisionesTest` | Decisiones DC1–DC9, MC/DC MC1–MC3 | 14 |
| dominio | `TarifaTest` | Decisiones DC10–DC13, MC/DC MC4–MC12 | 7 |
| ui | `ConsolaTest` | Decisiones UI1–UI7, MC/DC MC13–MC19 | 12 |
| ui | `EntradaTecladoTest` | Decisiones UI8 | 3 |
| app | `ControladorParkingTest` | Decisiones UI9 | 3 |
| | **Total** | | **104** |

- Tecnologías: JUnit 5 (`@Nested`, `@ParameterizedTest` con `@CsvSource` y `@CsvFileSource`), Surefire y JaCoCo.
- El identificador de cada caso del Paso 2 aparece en el `@DisplayName` del test.
- Hay 8 tests marcados como «Complementario» (getters, mensajes de las excepciones, `SalidaPantalla` y `Main`) y un caso extra: `ejecutar()` con la entrada vacía.

## Resultados (Surefire)

| Tests | Errores | Fallos | Omitidos | Éxito |
|---|---|---|---|---|
| 104 | 0 | 0 | 0 | 100 % |

| Paquete | Tests | Errores | Fallos | Omitidos | Éxito |
|---|---|---|---|---|---|
| `es.uclm.esi.iso2.parking.app` | 3 | 0 | 0 | 0 | 100 % |
| `es.uclm.esi.iso2.parking.dominio` | 86 | 0 | 0 | 0 | 100 % |
| `es.uclm.esi.iso2.parking.ui` | 15 | 0 | 0 | 0 | 100 % |

<img width="737" height="650" alt="image" src="https://github.com/user-attachments/assets/9b0449e8-20b6-4e86-a61a-703152efae68" />
## Cobertura (JaCoCo)

| Paquete | Instrucciones | Ramas | Líneas | Métodos | Clases |
|---|---|---|---|---|---|
| `dominio` | 100 % | 100 % | 64 | 17 | 3 |
| `ui` | 100 % | 100 % | 57 | 19 | 5 |
| `app` | 100 % | 100 % | 24 | 4 | 2 |
| `dominio.excepciones` | 100 % | n/a | 6 | 3 | 3 |
| **Total** | **100 % (538/538)** | **100 % (50/50)** | **151** | **43** | **13** |

Solo con los casos del Paso 2 (sin los complementarios), la cobertura ya es del **93,1 %** de instrucciones y del **100 %** de ramas, por encima del 80 % que pide el enunciado.

<img width="1094" height="188" alt="image" src="https://github.com/user-attachments/assets/a513fcc4-ff6b-42c3-bf05-2dd39ac9ca4e" />
## Cómo ejecutarlo

    mvn clean test
    mvn surefire-report:report-only

- Surefire: `target/reports/surefire.html`
- JaCoCo: `target/site/jacoco/index.html`

**Aviso:** en Windows, si el proyecto está en una ruta con «º» o con acentos, JaCoCo no genera el informe (escribe `jacoco.exe` en vez de `jacoco.exec`). Se soluciona sin tocar el `pom.xml` así:

    mvn clean test "-Djacoco.destFile=C:/temp/jacoco.exec" "-Djacoco.dataFile=C:/temp/jacoco.exec"

## Observaciones

- **No se ha encontrado ningún fallo en el código:** todos los resultados esperados del Paso 2 coinciden con la implementación.
- **Diferencias con el documento del Paso 2:**
  - El apartado 9 dice «MC1 es DC5», pero DC5 no llama a `calcularCosteDia(100, true)`, así que MC1 se ha implementado como un caso aparte (resultado 3,50 €).
  - En la tabla de decisiones de la consola, la columna «Decisión» está desplazada una fila. Los resultados esperados sí son correctos.
- En los casos pairwise con entrada nula (E1), la salida se calcula a partir de E2, como hace EU4.