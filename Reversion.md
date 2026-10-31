# Reversión

El pipeline tiene dos formas de volver atrás:
- **Automática:** si en el job de despliegue falla la prueba de humo o el SLO, un paso de reversión vuelve a la versión anterior.
- **Manual:** *Actions → CD → Run workflow* con la etiqueta de la imagen a la que se quiere volver. Antes de desplegar, verifica la firma de la imagen.

## Reversión en local (ejercicios previos)
Desplegué una versión v1 y una v2 con `scripts/deploy.sh` y volví a v1 con `scripts/rollback.sh`. También comprobé que la prueba de humo falla si se despliega una versión rota.

![Despliegue v1 y v2 en local](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/09-despliegue-v1-v2.png)
![Reversión a v1](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/10-rollback-v1.png)
![Prueba de humo en rojo](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/11-smoke-test-falla.png)

## Reversión manual en GitHub (ejecutada)
Con la versión 1.1.0 en producción lancé el CD a mano con la etiqueta `sha-019610d` (la versión 1.0.0). Corrió solo el job **Reversión manual**, que quedó en verde, y al consultar la aplicación respondió `1.0.0+sha.019610d` con el contenedor sano. Después volví a la 1.1.0 con la etiqueta `sha-6b60716`.

![CD manual con la Reversión manual en verde](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/29-reversion-manual.png)
![Antes (1.1.0) y después (1.0.0) de la reversión](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/29b-version-anterior.png)
