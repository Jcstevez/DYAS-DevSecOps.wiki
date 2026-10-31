# Cadena de suministro y desempeño (opcional)

## SBOM
Cada imagen se publica con su SBOM en formato CycloneDX (lista de todos los componentes que lleva dentro). El de mi imagen tiene 223 componentes, por ejemplo `tomcat-embed-core`. Sirve para saber rápido si una librería vulnerable nueva afecta a la imagen.

[Ver el SBOM de la imagen (JSON CycloneDX)](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/08-sbom-imagen.cdx.json)

## Firma de las imágenes
El workflow firma cada imagen con cosign sin llaves y, antes de desplegar o revertir, el pipeline verifica que la firma corresponda al workflow `cd.yml` de mi repositorio. Esa verificación es el paso *Verificar la firma de la imagen* del job de despliegue.

No ejecuté el ejercicio 6 (subir una imagen propia con una etiqueta falsa y comprobar que se rechaza).

## Métricas DORA
Ejecuté el workflow `dora.yml` una vez.

![Métricas DORA](https://raw.githubusercontent.com/Jcstevez/DYAS-DevSecOps/main/docs/evidencias/34-dora.png)

Cómo lo interpreto: con 3 despliegues exitosos y 0 fallidos, la tasa de fallos es 0 % y no hay datos de tiempo de restauración porque ningún despliegue falló (mi reversión fue una prueba manual, no la respuesta a un fallo). El tiempo de espera de 21 minutos es lo que tarda un cambio en llegar a producción pasando por todos los controles. La frecuencia de 3 por semana es alta porque hice todas las pruebas el mismo día, no es representativa de un uso normal.
