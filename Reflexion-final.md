# Reflexión final

Las respuestas las conecto con **CampusFix**, el proyecto del curso: una función nueva para App Sabana que permite reportar incidentes y daños en el campus.

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?
- **SAST** analiza **mi código**. Ejemplo del taller: CodeQL marcó el CSRF desactivado en `SeguridadConfig.java` (severidad 8.8). En CampusFix sería, por ejemplo, un endpoint de reportes que arma una consulta SQL concatenando lo que escribe el usuario.
- **SCA** analiza **las librerías que yo declaro** (el `pom.xml` o el `package.json`). Ejemplo del taller: `commons-text 1.9` con el CVE-2022-42889. En CampusFix sería una librería para subir las fotos de los daños con una vulnerabilidad conocida.
- **El escaneo de la imagen** mira **todo lo que queda empaquetado** en el contenedor: el sistema operativo base, el JRE y los `.jar`. Ejemplo: en el ejercicio 1, el mismo CVE apareció también dentro de `app.jar`; y en CampusFix podría aparecer un paquete del sistema operativo de la imagen base que yo nunca escogí a propósito.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?
Porque en Git nada se borra al borrar una línea: la llave sigue en el commit viejo y cualquiera que clone el repositorio la puede leer. Lo comprobé dos veces. En el ejercicio 2, la llave borrada siguió apareciendo en el commit `6ad7d8a`. Y esa misma noche me pasó sin querer: la rama de mi segundo intento todavía tenía la llave de prueba y Gitleaks hizo fallar el despliegue de `main`, porque revisa todas las ramas. En CampusFix, donde varias personas hacen push, una clave de la API de la universidad que alguien suba "un momentito" quedaría para siempre en el historial, y por eso la solución real es rotarla, no borrarla.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecería?
En las dependencias fallo con vulnerabilidades altas o críticas que ya tienen corrección, porque soy yo quien elige esas versiones y puedo subirlas. En la imagen solo fallo con las **críticas con corrección**, porque gran parte de lo que contiene (el sistema operativo base) lo mantiene otro, a menudo no hay parche todavía y un umbral muy estricto bloquearía el pipeline por algo que no puedo arreglar. En CampusFix lo endurecería poco a poco: primero incluir también las altas con corrección, y mantener la imagen base actualizada con Dependabot para que ese ruido baje.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigué?
El runner ejecuta código del repositorio **en mi propio computador**. Si alguien lograra meter un workflow malicioso (por ejemplo desde un fork), correría con acceso a mi máquina, a Docker y a los secretos del despliegue. Lo mitigué así: el repositorio exige aprobación para ejecutar workflows de Pull Requests de colaboradores externos; el job de despliegue solo corre en `main` y en tags y está atado al environment `produccion`; los secretos viven en ese environment, no en el repositorio; el runner corre aislado en WSL2 como servicio; y el interruptor `DESPLIEGUE=activo` permite apagarlo. En CampusFix, que alguna vez se demuestra desde un computador personal, esto importa porque ese equipo también sería el servidor de la demo.

## 5. ¿Qué tendría que cambiar para pasar de despliegue continuo a entrega continua?
Hoy cada cambio que llega a `main` y pasa los controles se despliega solo. En entrega continua el cambio quedaría **listo para desplegar**, pero el paso final sería una decisión humana: bastaría con agregar **revisores obligatorios** al environment `produccion` para que el job de despliegue espere una aprobación, o desplegar solo cuando se publique un tag. Para CampusFix tiene sentido, porque no querría que un cambio llegue a producción en plena presentación sin que alguien del equipo lo apruebe.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?
El escaneo solo busca vulnerabilidades **conocidas**, no si la imagen es la que construyó mi pipeline. Un atacante (o alguien con permiso de escritura en el registro) podría subir una imagen propia, con puerta trasera pero sin CVE conocidos, bajo una etiqueta que parece legítima como `sha-...`: el escaneo la aprobaría. La verificación de la firma la rechaza porque esa imagen no fue firmada por el workflow `cd.yml` de mi repositorio. Es un ataque a la cadena de suministro. (No ejecuté el ejercicio 6 que lo simula; esta respuesta se basa en cómo funciona el control.)

## Qué aprendí
El pipeline no solo detecta errores: también me enseñó a desconfiar de lo que "pasa en verde". Dos veces el pipeline me dio una lección real: el escáner de secretos que no vio mi primera llave por baja entropía, y el escáner que sí vio una rama olvidada y detuvo el despliegue.
