# Arquitectura verificada

La idea es que las decisiones de arquitectura no queden solo en un documento: se convierten en pruebas que detienen el pipeline.

| Reto | Atributo | Decisión | Prueba que lo evidencia | Etapa | Umbral |
|---|---|---|---|---|---|
| Cambiar la base de datos sin tocar las reglas de negocio | Modificabilidad | Arquitectura hexagonal con el puerto `RepositorioReservas` | `ArquitecturaTest` (ArchUnit) | Build, pruebas, cobertura y arquitectura | Una clase del dominio depende de Spring, JPA o un adaptador |
| Responder las consultas en semana de parciales | Rendimiento | Consulta por día con índice; servicio sin estado | `perf/slo.js` (k6) | Desplegar y verificar | p95 ≥ 500 ms o errores ≥ 1 % |
| No permitir dos reservas cruzadas | Integridad | Regla `seCruzaCon` en el dominio | Pruebas unitarias y de integración | Build, pruebas, cobertura y arquitectura | Falla una prueba o la cobertura del dominio < 80 % |

## Las reglas de ArchUnit y la cobertura
Las cuatro reglas de ArchUnit pasaron en verde, y la cobertura del dominio supera el umbral de 80 %.

![Cuatro reglas de ArchUnit en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/03-archunit-4-reglas.png)
![Cobertura del dominio con JaCoCo](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/02-jacoco-dominio.png)

## Una ejecución en rojo y su recuperación (ejercicio 3)
Reemplacé la validación de `registradaPor` en `Reserva.java` por `StringUtils.hasText` de Spring. El código compila y las pruebas de negocio pasan, pero el dominio ahora depende de un framework, y ArchUnit lo detecta: la regla `dominioNoDependeDeFrameworks` falla porque `Reserva.nueva` llama a `StringUtils.hasText`. Después lo corregí con un commit que revierte el cambio y el Pull Request volvió a verde.

![PR del ejercicio 3 en rojo](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/32a-ej3-archunit-pr-rojo.png)
![Log de la violación de ArchUnit](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/32b-ej3-archunit-log.png)
![PR recuperado en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/32c-ej3-recuperado-verde.png)

## El SLO contra el entorno desplegado
La prueba de carga con k6 corre contra la aplicación **ya desplegada** (no contra una de pruebas) y su reporte queda como artefacto `reporte-slo`.

![Resultado del SLO con k6](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/06-slo-k6.png)
