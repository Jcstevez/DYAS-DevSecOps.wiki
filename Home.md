# Taller de DevSecOps y Despliegue Continuo

**Autor:** Juan Camilo Estevez Otalora — juanesot@unisabana.edu.co
**Curso:** Diseño y Arquitectura de Software, Universidad de La Sabana
**Repositorio:** https://github.com/Jcstevez/DYAS-DevSecOps

## Propósito del taller
En este taller construí, sobre un servicio de reservas de salas con arquitectura hexagonal, el pipeline completo que pide el Proyecto 3: cada cambio se construye, se prueba, se valida contra las reglas de la arquitectura, pasa cuatro controles de seguridad, se publica como imagen versionada y se despliega en mi máquina, donde se comprueba con una prueba de humo y con el SLO antes de darlo por bueno.

## Cómo trabajé
Hice el taller de forma **individual**. Una consecuencia práctica: el ruleset de `main` exige un Pull Request con una aprobación, pero no tengo a un segundo revisor. Para poder fusionar mis propios cambios agregué a los administradores del repositorio a la lista de *bypass*, **solo para Pull Requests** (ver evidencia 21 en [Controles de seguridad](Controles-de-seguridad)). Los checks obligatorios siguen aplicando igual, y los cuatro Pull Requests de los ejercicios nunca se fusionaron.

## Contenido del Wiki
1. [El pipeline](El-pipeline)
2. [Arquitectura verificada](Arquitectura-verificada)
3. [Controles de seguridad](Controles-de-seguridad)
4. [Despliegue](Despliegue)
5. [Reversión](Reversion)
6. [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno)
7. [Reflexión final](Reflexion-final)

## La rama principal levanta con un comando
`mvn -B verify` termina en verde y `docker compose up -d --build` deja la API y PostgreSQL sanos, sin ningún secreto en el repositorio (las claves viven en un `.env` local que no se versiona y, en producción, en los secretos del environment).

![mvn verify en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/01-mvn-verify-resumen.png)
![Servicios sanos con docker compose](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/04-compose-healthy.png)
