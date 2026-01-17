# # 📘 Informe Técnico del Sistema de Adquisición, Análisis FFT y Visualización  
 ### **Proyecto:** Pipeline modular para adquisición serial, análisis espectral y graficación  
### **Fecha:11/12/2025  

---

# ## ✅ 1. Introducción

Este proyecto implementa un sistema modular y escalable para:

- Adquirir datos desde un **Raspberry Pi Pico** vía puerto serial.  
- Procesar la señal mediante una **FFT (Fast Fourier Transform)**.  
- Visualizar tanto la señal en el dominio del tiempo como su espectro de frecuencia.  

El sistema está diseñado con una arquitectura clara y profesional, separando:

- **adquisición**
- **análisis**
- **visualización**
- **ejecución principal**

Esto facilita mantenimiento, pruebas y futuras ampliaciones.

---

# ## ✅ 2. Arquitectura del Proyecto

```
app/
│
├── adquisicion/
│   ├── serial_reader.py      ← Lectura robusta desde el puerto serial
│  
├── analisis/
│   ├── analizador_fft.py     ← Clase FFT con ventanas y espectro positivo
│
├── visualizacion/
│   ├── graficador.py         ← Gráficas de señal y FFT
│
└── main.py                   ← Orquestación del sistema
├── puertos.py            ← Detección de puertos disponibles

```

Cada módulo cumple una función específica y se integra sin dependencias circulares.

---

# ## ✅ 3. Módulo de Adquisición (`serial_reader.py`)

Este módulo se encarga de:

- Abrir el puerto serial.
- Leer líneas enviadas por el Raspberry Pi Pico.
- Detectar listas enviadas como:  
  ```
  [0.12, 0.15, 0.18, ...]
  ```
- Convertirlas a `float`.
- Acumular muestras hasta llegar a `NUM_MUESTRAS`.

### **Características clave**
- Manejo de errores.
- Soporte para listas.
- Ignora líneas vacías o corruptas.
- Compatible con cualquier frecuencia de muestreo enviada por el Pico.

---

# ## ✅ 4. Módulo de Puertos (`puertos.py`)

Permite listar los puertos COM disponibles en el sistema.

Esto es útil para:

- Detectar automáticamente el puerto donde está conectado el Pico.
- Evitar errores por usar un puerto incorrecto.

---

# ## ✅ 5. Módulo de Análisis FFT (`analizador_fft.py`)

Este módulo implementa:

- FFT recursiva Cooley–Tukey.
- Ventanas:
  - rectangular  
  - Hann  
  - Hamming  
  - Blackman  
- Magnitudes normalizadas.
- Fases.
- Frecuencia dominante.
- Preservación de la señal original.
- Validación de potencia de 2.

### **Salida del método `fft()`**
- `frecuencias`
- `X_pos` (espectro complejo positivo)
- `magnitudes`
- `fases`

---

# ## ✅ 6. Módulo de Visualización (`graficador.py`)

Genera dos gráficos:

1. **Señal en el dominio del tiempo**
2. **Espectro FFT**

Incluye:

- Rejilla
- Líneas limpias
- Validación de longitudes
- Opción para guardar la figura

---

# ## ✅ 7. Código del Raspberry Pi Pico

El Pico envía listas de voltajes:

```python
[0.45, 0.47, 0.48, ...]
```

El código usa:

- ADC en GP26
- Conversión a voltaje
- Muestreo a frecuencia aproximada
- Envío de bloques de 128 muestras
---

# ## ✅ 8. Archivo Principal (`main.py`)

Orquesta todo el sistema:

1. Detecta puerto (opcional)
2. Lee datos desde el Pico
3. Ejecuta FFT
4. Grafica resultados
---

# ## ✅ 9. Flujo Completo del Sistema

```
Raspberry Pi Pico → Puerto Serial → PC
        ↓
serial_reader.py → señal cruda
        ↓
analizador_fft.py → espectro de frecuencia
        ↓
graficador.py → gráficos en ventana Matplotlib
        ↓
main.py → control general
```

---

# ## ✅ 10. Pruebas sin Hardware

El sistema puede probarse sin el Pico usando:

- Señales simuladas (senoides, ruido)
- Archivos de texto
- Puertos virtuales

Esto permite validar FFT y graficación sin hardware real.

---

# ## ✅ 11. Conclusión

El proyecto está completamente modularizado y funcional.  
Todos los módulos actualizados son compatibles entre sí y permiten:

- Adquisición robusta  
- Procesamiento espectral preciso  
- Visualización clara  
- Integración con Raspberry Pi Pico  

El sistema está listo para ampliaciones como:

- adquisición en tiempo real  
- interfaz gráfica  
- filtros digitales  
- análisis multicanal  
sin mas que hacer referencia me despido 
……….Merry Christmas ……..
             (\_/)
             ( •_•)   ❄️
             / >🎁    
