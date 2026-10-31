# Controles de seguridad

Hay cuatro controles automáticos (SAST, SCA, secretos e imagen) más Dependabot. Para comprobar que realmente detienen el pipeline, hice los ejercicios 1, 2 y 4 como Pull Requests que **no se fusionaron**: quedaron cerrados como evidencia.

![Resumen de los controles de seguridad](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/07-controles-seguridad.png)

## Ejercicio 1: dependencia con una vulnerabilidad conocida (SCA e Imagen)
Agregué `commons-text 1.9` al `pom.xml`. Esa versión tiene el **CVE-2022-42889** (ejecución remota de código por interpolación de variables, severidad crítica) y ya existe la corrección en la `1.10.0`. Fallaron **SCA** e **Imagen**: el primero la ve en el `pom.xml` y el segundo la ve empaquetada dentro del `app.jar` de la imagen.

![PR del ejercicio 1 bloqueado](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/30a-ej1-sca-pr-rojo.png)
![Log del job SCA](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/30b-ej1-sca-log.png)
![Log del job Imagen](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/30c-ej1-imagen-log.png)

## Ejercicio 2: una llave en un archivo de configuración (Secretos)
Agregué una llave inventada a `application.properties`, hice commit, luego borré la línea y hice **otro** commit. Gitleaks sigue fallando porque la llave está en el historial (regla `generic-api-key`, commit `6ad7d8a`). Con una llave real no basta con borrarla: hay que **rotarla**.

La primera vez que lo intenté, el job salió en verde: la llave que generé solo tenía caracteres hexadecimales y su entropía quedó por debajo del umbral de la regla, así que Gitleaks la ignoró. La repetí con una llave de 40 caracteres alfanuméricos (entropía 4.57) y ahí sí la detectó. Aprendí que un escáner de secretos depende de heurísticas y que no se debe confiar a ciegas en que "no encontró nada".

![PR del ejercicio 2 bloqueado](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/31a-ej2-secretos-pr-rojo.png)
![Log del job Secretos](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/31b-ej2-secretos-log.png)
![Gitleaks ejecutado en local](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/31c-ej2-secretos-local.png)

## Ejercicio 4: un hallazgo de SAST sin tratar
Borré la excepción del hallazgo H-01 (CSRF desactivado en `SeguridadConfig.java`, severidad 8.8) de `.github/codeql/excepciones-sast.txt`. El quality gate falló con `QUALITY GATE DE SAST FALLIDO`: una excepción solo es válida si el hallazgo está registrado y justificado en `docs/seguridad.md`.

![PR del ejercicio 4 bloqueado](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/33a-ej4-sast-pr-rojo.png)
![Log del job SAST](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/33b-ej4-sast-log.png)

## Dependabot y CodeQL
Dependabot está activo para alertas y para actualizaciones de versiones; CodeQL corre con configuración avanzada.

![Dependabot](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/14-dependabot.png)
![CodeQL con configuración avanzada](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/14b-codeql-configuracion-avanzada.png)

## Protección de la rama principal
`main` está protegida con un ruleset: Pull Request obligatorio, una aprobación, los cinco checks obligatorios, sin *force push* y sin poder borrar la rama.

![Ruleset proteger-main](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/16a-ruleset-proteger-main.png)
![Exige una aprobación](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/16b-ruleset-pr-1-aprobacion.png)
![Checks requeridos](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/16c-ruleset-checks-requeridos.png)
![Sin force push](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/16d-ruleset-sin-force-push.png)
![PR bloqueado por falta de aprobación](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/17-pr-bloqueado-aprobacion.png)

### Una limitación que declaro
Como trabajé solo, no hay quién apruebe mis Pull Requests. Agregué el rol de administrador a la lista de *bypass* **solo para Pull Requests** (no permite empujar directo a `main`). En un equipo real este atajo no existiría: la aprobación de otra persona es justamente el control.

![Bypass solo para Pull Requests](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/21-ruleset-bypass-solo-prs.png)
![Fusión del PR con bypass](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/23-pr-bypass-fusion.png)
