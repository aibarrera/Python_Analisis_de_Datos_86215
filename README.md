# Python para Análisis de Datos · Comisión 86215

Material de apoyo del curso. Acá vas a encontrar los notebooks de cada clase, para abrirlos y practicar desde el navegador, **sin instalar nada**.

**Instructora:** Ailén Iglesias Barrera

Sábados de 10 a 13hs

## 📁 Contenido

| Archivo | Qué es |
|---|---|
| `clase1_alumnos.ipynb` | Notebook de la Clase 1: datos, variables y colecciones. Lo completamos en clase |
| `clase1_repaso.ipynb` | Repaso para hacer durante la semana, desde cero, con autoevaluación |
| `Clase2_Parte1_Repaso_Modulo1_alumnos.ipynb` | Clase 2 · Parte 1: repaso del Módulo 1 (variables, colecciones, control de flujo y listas por comprensión) |
| `Clase2_Parte2_Modulo2_Funciones_alumnos.ipynb` | Clase 2 · Parte 2: Módulo 2 (funciones, argumentos, `map`/`filter`, `lambda`, `sorted` y módulos) |
| `Clase3_Parte1_Repaso_alumnos.ipynb` | Clase 3 · Parte 1: repaso del Módulo 2 |
| `Clase3_Parte2_NumPy_alumnos.ipynb` | Clase 3 · Parte 2: Módulo 3 (NumPy: arrays, vectorización, broadcasting, máscaras y agregaciones) |
| `Clase4_Parte1_Repaso_NumPy_alumnos.ipynb` | Clase 4 · Parte 1: repaso de NumPy |
| `Clase4_Parte2_Pandas_v2_alumnos.ipynb` | Clase 4 · Parte 2: Módulo 4 (pandas: Series, DataFrame, lectura de CSV, EDA, `loc`/`iloc`, filtros, índices, operaciones y estadísticas) |
| `Clase5_Parte1_Pandas.ipynb` | Clase 5 · Parte 1: pandas, lo que faltó del Módulo 4 (índices, operaciones y alineación por etiquetas, estadísticas) |
| `Clase5_Parte2_Modulo5_alumnos.ipynb` | Clase 5 · Parte 2: Módulo 5 (`groupby`, gráficos, valores faltantes, strings y fechas) |

> Cada semana se suman nuevos notebooks.

> 📘 **La teoría oficial está en las presentaciones del aula virtual.** Los notebooks las acompañan con práctica y no las reemplazan: en cada sección se indica qué presentación consultar.

## 🛠️ ¿Con qué herramientas trabajamos?

| Herramienta | Cuándo | Necesita instalación |
|---|---|---|
| **Google Colab** | Principal herramienta por ahora | No (solo una cuenta de Google) |
| **Jupyter online** (JupyterLite) | Alternativa si no tenés cuenta de Google | No |
| **Versión de escritorio** (Anaconda o editor de texto) | La vemos y profundizamos durante la semana | Sí |

---

## 1 · Google Colab (herramienta principal)

**Colab** es un entorno de notebooks de Google que funciona desde el navegador. Python ya viene instalado y el código se ejecuta en la nube.

### Abrir un notebook de este repositorio
Hacé clic en el botón de cada notebook:

| Notebook | Abrir |
|---|---|
| Clase 1 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/clase1_alumnos.ipynb) |
| Repaso | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/clase1_repaso.ipynb) |
| Clase 2 · Parte 1 (repaso Módulo 1) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase2_Parte1_Repaso_Modulo1_alumnos.ipynb) |
| Clase 2 · Parte 2 (Módulo 2: funciones) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase2_Parte2_Modulo2_Funciones_alumnos.ipynb) |
| Clase 3 · Parte 1 (repaso Módulo 2) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase3_Parte1_Repaso_alumnos.ipynb) |
| Clase 3 · Parte 2 (Módulo 3: NumPy) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase3_Parte2_NumPy_alumnos.ipynb) |
| Clase 4 · Parte 1 (repaso NumPy) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase4_Parte1_Repaso_NumPy_alumnos.ipynb) |
| Clase 4 · Parte 2 (Módulo 4: pandas) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase4_Parte2_Pandas_v2_alumnos.ipynb) |
| Clase 5 · Parte 1 (pandas: lo que faltó del Módulo 4) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase5_Parte1_Pandas.ipynb) |
| Clase 5 · Parte 2 (Módulo 5: groupby, gráficos, faltantes, strings, fechas) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aibarrera/Python_Analisis_de_Datos_86215/blob/main/Clase5_Parte2_Modulo5_alumnos.ipynb) |

### Cómo se usa
1. **Iniciá sesión** con tu cuenta de Google si te lo pide.
2. **Guardá tu propia copia** para no perder tus cambios: menú **Archivo → Guardar una copia en Drive**. *Los cambios que hagas en el notebook original no se guardan en GitHub.*
3. Un notebook tiene **celdas de texto** y **celdas de código**. Para ejecutar una celda de código: hacé clic en ella y presioná **`Shift + Enter`** (o el botón ▶ de la izquierda).
4. **Ejecutá las celdas en orden, de arriba hacia abajo.** Si saltás una, puede aparecer un error porque falta algo que se definía antes.
5. Para agregar celdas usá los botones **+ Código** y **+ Texto** de la barra superior.
6. Si algo se traba o querés empezar de cero: **Entorno de ejecución → Reiniciar sesión**. Para ejecutar todo de una vez: **Entorno de ejecución → Ejecutar todas**.
7. Para guardar una copia en tu computadora: **Archivo → Descargar → Descargar .ipynb**.

> 💡 Si en el notebook aparece un **error** en rojo, no pasa nada: leé la **última línea**, dice qué falló.

### 📊 Clases 4 y 5 (pandas): los archivos de datos
- **`titanic.csv`** (Clases 4 y 5): en Colab no hace falta subir nada. Si el archivo no está, el notebook lo descarga solo desde internet.
- **`goldprice.csv`** (Clase 5 · Parte 2, sección de fechas): **bajalo del aula virtual** (Módulo 5) y subilo a Colab desde el panel de archivos de la izquierda (ícono de carpeta → **Subir**). Tiene que quedar en la misma carpeta que el notebook.
- **`delitos2019.csv`** (TP integrador): también del aula virtual, se sube de la misma manera.
- **En tu computadora:** poné los archivos en la misma carpeta que el notebook.

> ⚠️ Los archivos que subís a Colab **se borran al cerrar la sesión**: si volvés otro día, hay que subirlos de nuevo.

---

## 2 · Jupyter online (alternativa sin cuenta)

👉 **<https://jupyter.org/try-jupyter/lab/>**

Es **JupyterLite**: una versión de Jupyter que corre **dentro de tu navegador**, sin cuenta y sin instalar nada.

### Cómo se usa
1. Abrí el enlace y esperá a que cargue (la primera vez puede tardar un poco).
2. Descargá el notebook desde este repositorio: abrí el archivo `.ipynb` en GitHub y hacé clic en el botón **Download raw file** (ícono de descarga, arriba a la derecha del archivo).
3. En el panel de archivos de la izquierda, usá el botón **Upload** (flecha hacia arriba) y elegí el notebook descargado.
4. Hacé doble clic para abrirlo. Si te pide un *kernel*, elegí **Python**.
5. Ejecutá cada celda con **`Shift + Enter`**, de arriba hacia abajo.

### Para tener en cuenta
- Tu trabajo **se guarda en el navegador**, no en la nube. Para conservarlo, **descargá el notebook** (clic derecho sobre el archivo → **Download**).
- Es más lento que Colab y algunas librerías pueden no estar disponibles o necesitar instalación.
- Para las Clases 4 y 5 (pandas), subí también los archivos de datos (`titanic.csv`, `goldprice.csv`) junto al notebook, porque acá la descarga automática puede no funcionar.
- Si cambiás de navegador o borrás los datos del sitio, el trabajo puede perderse.

---

## 3 · Versión de escritorio (la vemos durante la semana)

Durante la semana vamos a ver y a profundizar en cómo trabajar **en tu computadora**:
- **Anaconda** (instala Python y Jupyter): <https://www.anaconda.com/download>
- **Un editor de texto**, por ejemplo **Visual Studio Code** con la extensión *Jupyter*: <https://code.visualstudio.com/>
- Documentación de Jupyter: <https://jupyter.org/install>

*No hace falta instalar nada antes de esa instancia.*

---

## ⌨️ Atajos útiles

| Atajo | Qué hace |
|---|---|
| `Shift + Enter` | ejecuta la celda y pasa a la siguiente |
| `Ctrl + Enter` | ejecuta la celda y se queda en ella |
| `Ctrl + M` luego `B` (Colab) | agrega una celda de código debajo |

## 🔗 Recursos vistos en clase
- [Encuesta de Sueldos 2026.01 · OpenQube](https://sueldos.openqube.io/encuesta-sueldos-2026.01/): datos reales que usamos como ejemplo.
- [Documentación de NumPy](https://numpy.org/doc/stable/): referencia oficial (Clases 3 y 4).
- [Documentación de pandas](https://pandas.pydata.org/docs/): referencia oficial (Clases 4 y 5).
- [Intro to data structures · pandas](https://pandas.pydata.org/docs/user_guide/dsintro.html): Series y DataFrame, de donde salen las definiciones del notebook de la Clase 4.
- [Group by: split-apply-combine · pandas](https://pandas.pydata.org/docs/user_guide/groupby.html): `groupby` (Clase 5).
- [Working with missing data · pandas](https://pandas.pydata.org/docs/user_guide/missing_data.html): valores faltantes (Clase 5).
- [Time series / date functionality · pandas](https://pandas.pydata.org/docs/user_guide/timeseries.html): fechas (Clase 5).

## 📝 Sobre el material
Los datos de ejemplo son **ficticios** (la cadena de tiendas **ModaSur** de las Clases 2 y 3 y del repaso de la Clase 4), salvo los números de la Encuesta de Sueldos, que se citan con su fuente, el **Titanic** (`titanic.csv`, Clases 4 y 5) y el **precio del oro** (`goldprice.csv`, Clase 5), que son datasets públicos muy usados para aprender análisis de datos. Los desafíos del aula virtual y el TP integrador usan estos mismos archivos y `delitos2019.csv`.

En la Clase 2, la parte 2 crea un archivo `modulo_modasur.py` al ejecutarse (con `%%writefile`): no hace falta descargarlo, el propio notebook lo genera.

---
### Sitio para aprender estadistica

- https://www.khanacademy.org/math/probability

### Sitio de los Analistas de Datos y Cientificos de Datos

- https://www.kaggle.com/

### Sitio de descarga de Anaconda

- https://www.anaconda.com/download/success


### Sitio de proyectos / librerias mas grande del mundo con Python

- https://pypi.org/

## 4 Etapas del Análisis de Datos

### Primer etapa de AD

- Recolección de Datos (Fuentes)
  1. Base de Datos
  2. Archivos txt, csv, xls, etc
  3. Webs
  4. APIs (Application Program Interface) - Interfaces 

### Segunda etapa de AD  

- Limpieza (quizas es el mas costoso en esfuerzo)
  1. Ordenamiento
  2. Depuración 
  3. Busqueda de datos confiables y consistentes

### Tercer etapa de AD

- Análisis 
  1. Herramientas (tecnica de Python)
  2. Estadistica 
  3. Metodologia de construcción de Dashboards

### Cuarta etapa de AD

- Presentación de la información
- Storytelling 
- **Conclusiones**

- SE TOMAN DECISIONES

"El AD no sirve si no se toman decisiones"
