# El pipeline

El pipeline tiene dos workflows: `ci.yml` (se ejecuta en cada push y en cada Pull Request) y `cd.yml` (se ejecuta en cada push a `main`, en cada tag `vX.Y.Z` y manualmente para revertir). El CD reutiliza el CI completo, así que nada se publica ni se despliega si el CI no pasó.

## ci.yml: cinco jobs, cada uno detiene el pipeline
| Job | Qué hace con mis palabras | Umbral que lo detiene |
|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila, corre las pruebas unitarias y de integración (con Testcontainers contra una PostgreSQL real), mide la cobertura con JaCoCo y ejecuta las reglas de arquitectura con ArchUnit. | Falla una prueba, la cobertura del dominio baja de 80 % o una clase del dominio depende de Spring, JPA o un adaptador. |
| **SAST (CodeQL)** | Analiza el código fuente buscando patrones inseguros (por ejemplo CSRF desactivado). Un script lee el reporte y revisa cada hallazgo. | Hallazgo con severidad ≥ 7.0 que no esté registrado como excepción **y** documentado en `docs/seguridad.md`. |
| **SCA (dependencias con Trivy)** | Revisa las librerías del `pom.xml` contra bases de vulnerabilidades conocidas (CVE). | Vulnerabilidad **alta o crítica que ya tiene versión corregida**. |
| **Secretos (Gitleaks)** | Busca llaves y contraseñas en todo el historial de Git, no solo en los archivos actuales. | Cualquier secreto encontrado, incluso si ya se borró del código. |
| **Imagen Docker y escaneo (Trivy)** | Construye la imagen, la escanea y genera el SBOM (lista de componentes) en formato CycloneDX. | Vulnerabilidad **crítica con corrección** dentro de la imagen. |

Cada job publica su reporte como artefacto, y los cinco son checks obligatorios en el ruleset de `main`.

![PR con los checks en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/15-pr-checks-verdes.png)

## cd.yml: del código a producción
1. **CI:** el mismo `ci.yml`, como primera etapa.
2. **Publicar la imagen en GHCR:** sube la imagen con dos etiquetas (la versión del `pom.xml` y `sha-<commit>`), la firma con cosign sin llaves (keyless, con la identidad del workflow) y adjunta el SBOM.
3. **Desplegar y verificar:** corre en mi **runner autohospedado** y solo si la variable `DESPLIEGUE` está en `activo`. Verifica la firma de la imagen, la despliega por *digest* con Docker Compose, ejecuta la **prueba de humo** y la **prueba de carga del SLO** (k6). Si algo falla, el paso de **reversión automática** vuelve a la versión anterior.
4. **Reversión manual:** se lanza desde *Actions → CD → Run workflow* con una etiqueta de imagen; verifica la firma, despliega esa versión y repite la prueba de humo.

Un grupo de concurrencia (`despliegue-produccion`) evita que dos despliegues corran a la vez.

### Umbrales del despliegue
| Prueba | Umbral |
|---|---|
| Prueba de humo | Sin credenciales la API responde 401; el rol CONSULTA no puede crear reservas; el flujo principal responde bien. |
| SLO (k6, 20 it/s durante 30 s) | p95 < 500 ms y errores < 1 %. |

![Primera ejecución del CD](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/12-cd-primera-ejecucion.png)
