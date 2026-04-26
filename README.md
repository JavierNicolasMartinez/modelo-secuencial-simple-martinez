# Modelo Secuencial Simple con TensorFlow.js

Este proyecto es una aplicación web interactiva que entrena un modelo de Machine Learning en el navegador utilizando **TensorFlow.js**. El objetivo del modelo es aprender a predecir la función matemática lineal:

$$ y = 2x + 6 $$

El sistema ha sido diseñado con una interfaz moderna y atractiva ("Glassmorphism") y proporciona feedback en tiempo real sobre el proceso de entrenamiento.

## 🚀 Características

- **Entrenamiento en tiempo real:** Entrena un modelo neuronal denso directamente en tu navegador sin necesidad de servidores backend.
- **Visualización de progreso:** Barra de progreso y contador de épocas interactivo.
- **Predicción dinámica:** Una vez que el modelo termina de entrenar, permite ingresar cualquier valor de `X` y realiza la predicción de `Y` al instante, con animaciones fluidas.
- **Configuración solicitada:** 
  - Forma de los tensores: `[9, 1]` (9 muestras, 1 variable).
  - Valores de origen (X): Inicia en `-6` incrementando de a 1, hasta `2`.
  - Épocas de entrenamiento: `350`.

## 🛠️ Tecnologías Utilizadas

- **HTML5 & CSS3:** Para la estructura y un diseño premium, dinámico y estético.
- **JavaScript (ES6):** Lógica de control e interactividad.
- **TensorFlow.js:** Biblioteca de Machine Learning para entrenar y ejecutar el modelo secuencial en la web.

## 📥 Cómo utilizar / Clonar el Repositorio

Si deseas probar el proyecto localmente o utilizarlo como base, sigue estos pasos:

### 1. Clonar el repositorio

Abre tu terminal y ejecuta el siguiente comando:

```bash
git clone https://github.com/JavierNicolasMartinez/modelo-secuencial-simple-martinez.git
```

### 2. Acceder al directorio

```bash
cd modelo-secuencial-simple-martinez
```

### 3. Ejecutar el proyecto

Ya que el proyecto utiliza HTML, CSS, y JS puro con TensorFlow.js cargado vía CDN, **no necesitas instalar dependencias de Node.js ni compilar nada**.

Tienes dos formas sencillas de ejecutarlo:

**Opción A: Extensión de Live Server (Recomendado)**
Si usas **Visual Studio Code**, instala la extensión [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).
1. Abre el archivo `index.html` en VS Code.
2. Haz clic derecho y selecciona **"Open with Live Server"**.

**Opción B: Servidor Python**
Si tienes Python instalado, puedes levantar un servidor web local rápidamente.
En tu terminal (dentro de la carpeta del proyecto), ejecuta:
```bash
# Para Python 3
python -m http.server 8000
```
Luego, abre tu navegador e ingresa a `http://localhost:8000`.

*(Nota: Evita abrir el archivo `index.html` directamente haciendo doble clic desde el explorador de archivos, ya que los navegadores modernos pueden bloquear ciertas funcionalidades por políticas de CORS).*

## 🧠 Funcionamiento Técnico

El código JavaScript (`index.js`) sigue este flujo:

1. **Definición del Modelo:** Crea un modelo `tf.sequential()` y le añade una capa densa (fully connected) con una sola neurona y un `inputShape` de `[1]`.
2. **Compilación:** Utiliza el optimizador `sgd` (Stochastic Gradient Descent) y la función de pérdida `meanSquaredError` (Error Cuadrático Medio).
3. **Tensores:** Transforma los arrays de JavaScript en tensores 2D de TensorFlow con dimensiones `[9, 1]`.
4. **Entrenamiento (`fit`):** Se entrena por 350 épocas utilizando `callbacks` para enviar la información a la barra de progreso de la interfaz.
5. **Inferencia (`predict`):** Cuando el usuario ingresa un número, se convierte en un tensor, pasa por el modelo y el resultado se sincroniza al DOM utilizando `.dataSync()`.

---
**Autor:** Javier Nicolás Martínez
**Institución:** Instituto Politécnico Formosa
