# 🧠 Procesamiento y Análisis de Datos - NLP

**Asignatura:** Fundamentos del Procesamiento de Lenguaje Natural

**Entrega:** Trabajo Final

**Universidad:** Deusto

## Configuración del entorno (Mac con Apple Silicon)

Para acelerar el entrenamiento en Mac M1/M2/M3/M4, se recomienda usar TensorFlow con GPU (Metal):

```bash
# 1. Crear entorno con Python 3.11 (requerido para tensorflow-metal)
conda create -n tf_gpu python=3.11 -y
conda activate tf_gpu

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Registrar kernel en Jupyter
python -m ipykernel install --user --name=tf_gpu --display-name="Python 3.11 (GPU)"

# 4. En Jupyter: Kernel → Change Kernel → "Python 3.11 (GPU)"
```
