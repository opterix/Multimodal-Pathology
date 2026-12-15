# Fractal Generators for Histopathology

Proyecto que ajusta el modelo generativo **FractalGen** con imágenes de histopatología
de **PanNuke** (mama, colon y pulmón, 256 × 256 px) y lo aplica a dos tareas:

- **Generación:** crea imágenes de tejido sintético condicionadas por órgano.
- **Restauración:** repara zonas dañadas regenerando solo los parches afectados; 
   el resto de la imagen se conserva sin cambios.

## Cómo funciona

1. **Datos (notebook 01).** Se cargan las imágenes de PanNuke, se mide la calidad de cada una (brillo,
   contraste, zonas negras o blancas, nitidez, duplicados) y se descartan las dañadas. Queda un conjunto
   limpio con partición entrenamiento/validación.
2. **Entrenamiento (notebook 02).** Se parte de FractalMAR-Base, preentrenado en ImageNet-256, y se ajusta
   a los tres órganos (checkpoints reanudables en Drive).
3. **Evaluación (notebook 03).** Se calibra la guía *classifier-free* (CFG) y se miden FID, KID, IS y la
   exactitud de un clasificador de órganos (ResNet18) sobre las imágenes generadas.
4. **Restauración.** Se detecta el daño, se divide la imagen en parches de 16 × 16 y se regeneran solo los
   que tienen algún píxel dañado, en orden aleatorio y con la guía del órgano. Como comparación, se
   calcula también un *inpainting* clásico (OpenCV Telea).
5. **Aplicación (notebook 04).** El backend carga el modelo en la GPU y expone la API; el frontend la
   consume desde el navegador.

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] --> F["Frontend<br/>Gradio · sin GPU"]
    F -- "HTTP / JSON" --> B["Backend<br/>FastAPI · GPU"]
    B --> M["FractalGen<br/>(fine-tuning)"]
    B --> C["Clasificador de órganos<br/>ResNet18"]
```

## Datos y pesos: qué va dónde

El repositorio contiene **solo código**. Los datos y los modelos entrenados pesan cientos de MB y viven
en Google Drive, en la carpeta definida por `DRIVE_ROOT` en `config.py` (por defecto
`MyDrive/ProyectV0/fractal_histopatologia_256/`):

Con `checkpoints/` y `data/` ya en Drive **no hace falta volver a entrenar**: basta con ejecutar el
notebook 04. 

## Inicio rápido (Google Colab)

1. Subir este repositorio a GitHub y reemplazar `REPO_URL` (primera celda) en cada notebook por su URL.
2. Con los datos y el modelo ya en Drive, abrir `notebooks/04_aplicacion.ipynb` y ejecutarlo en un
   entorno con GPU. 
3. Para repetir todo el proceso desde cero, ejecutar en orden `01_datos`, `02_entrenamiento` y
   `03_evaluacion` antes del 04.


## Ejecución local 
```

La interfaz queda en <http://127.0.0.1:7860>, con las pestañas *Restauración*, *Generación* y *Métricas*.

> La API no tiene autenticación y escucha solo en `127.0.0.1`. Para usarla desde otra máquina hay que
> protegerla (túnel SSH o proxy con autenticación).


## Limitaciones

- Las imágenes generadas o restauradas son sintéticas. Es un prototipo de investigación y **no debe
  usarse para diagnóstico clínico**.
- La generación a 256 px es lenta (~60 s por imagen con muestreo de calidad en una GPU L4).
- La detección automática de daño marca píxeles casi negros, casi blancos y zonas totalmente planas; las
  regiones blancas legítimas del tejido pueden confundirse con daño. En ese caso se puede subir una
  máscara propia.

## Créditos

- Modelo base: [FractalGen](https://github.com/LTH14/fractalgen) (licencia MIT). Li, T., Sun, Q., Fan, L.,
  He, K. *Fractal Generative Models*. arXiv:2502.17437, 2025.
- Datos: PanNuke (Gamper et al.), imágenes histopatológicas de 19 tipos de tejido con anotaciones de
  núcleos; aquí se usan mama, colon y pulmón.
