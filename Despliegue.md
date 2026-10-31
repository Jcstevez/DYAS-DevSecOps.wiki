# Despliegue

## Imagen versionada en GHCR
Cada ejecución del CD publica la imagen en GitHub Container Registry con la etiqueta de la versión (la del `pom.xml`) y la etiqueta `sha-<commit>`, y la firma sin llaves con cosign.

![Imagen en GHCR](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/13-ghcr-imagen.png)

## Runner autohospedado
El despliegue corre en mi propia máquina: un runner dentro de WSL2 (Ubuntu), instalado como servicio de systemd, con las etiquetas `self-hosted`, `linux` y `dyas`. Usa el Docker Desktop de mi equipo.

![Runner en estado Idle](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/18-runner-idle.png)
![Servicio del runner activo](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/18b-runner-servicio-activo.png)

## Environment `produccion`
El job de despliegue usa un *environment* llamado `produccion`, limitado a la rama `main` y a los tags `v*`. Ahí viven los **secretos** (contraseña de PostgreSQL y claves de los usuarios de la API) y las **variables** (nombre de la base, usuarios, URL de la app). Los valores no aparecen en el repositorio ni en los logs. Además, una variable de repositorio `DESPLIEGUE=activo` actúa como interruptor: si no está en `activo`, el job de despliegue se omite.

![Environment produccion sin mostrar valores](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/20-environment-produccion.png)
![Variable DESPLIEGUE](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/22-variable-despliegue.png)

## Primer despliegue automático
Al fusionar el Pull Request #8, el CD corrió completo: CI, publicación en GHCR y **Desplegar y verificar** en verde (firma verificada, despliegue por digest, prueba de humo y SLO). La aplicación respondió con la versión desplegada.

![CD completo en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/24-primer-despliegue.png)
![Versión desplegada y contenedores sanos](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/25-despliegue-verificado.png)
![Fusión del PR de release](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/26-pr-release-fusionado.png)

## Tag v1.1.0 publicado y desplegado
Subí la versión del `pom.xml` a **1.1.0**, la fusioné con un Pull Request y creé el tag `v1.1.0` (con su entrada en `CHANGELOG.md`). El CD del tag construyó y desplegó la versión 1.1.0.

La primera ejecución del tag falló en **Secretos**, no en el despliegue: la rama de mi segundo intento del ejercicio 2 aún contenía la llave de prueba en su historial y Gitleaks revisa todas las ramas. Al borrar esa rama del remoto y relanzar los jobs fallidos, el CD quedó en verde.

![CD del tag v1.1.0 en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/27-tag-v110-despliegue.png)
![Versión 1.1.0 desplegada](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/28-version-110-desplegada.png)
