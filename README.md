# 📊 Gestión de Municipios con Python e Interfaz Interactiva

Este proyecto es una aplicación interactiva desarrollada en Python (usando Google Colab) que permite gestionar información básica de municipios, incluyendo población urbana y rural, así como sus porcentajes y clasificación.

## 🚀 Funcionalidades

* ➕ **Agregar municipios**
* ✏️ **Editar municipios** *(en desarrollo)*
* ❌ **Eliminar el último municipio agregado**
* 📄 **Imprimir información de municipios**
* 📥 **Exportar datos a archivo CSV**

## 🧠 Lógica del programa

Para cada municipio se calcula:

* Población total
* Porcentaje de población urbana
* Porcentaje de población rural
* Clasificación:

  * 🌿 Rural (< 40% urbano)
  * 🏘️ Semiurbana (40% - 59%)
  * 🌆 Urbana (≥ 60%)

## 🛠️ Tecnologías utilizadas

* Python 3
* Google Colab
* `ipywidgets` para la interfaz gráfica
* `csv` para exportación de datos

## 📦 Estructura de datos

Cada municipio se guarda como una lista:

```
[nombre, hab_urbano, hab_rural, total, %urbano, %rural]
```

## ▶️ Cómo usar

1. Abre el archivo en **Google Colab**
2. Ejecuta todas las celdas
3. Ingresa:

   * Nombre del municipio
   * Habitantes urbanos
   * Habitantes rurales
4. Selecciona una opción del menú:

   * Agregar
   * Editar
   * Eliminar
   * Imprimir
   * Descargar
5. Presiona el botón **"Ejecutar"**

## 📁 Exportación de datos

Los datos se descargan en formato CSV con el nombre:

```
poblacion_municipios.csv
```

> Nota: Actualmente hay un pequeño error en el nombre del archivo descargado (`municipios.csv`). Se recomienda corregirlo para que coincida.

## ⚠️ Mejoras futuras

* Implementar funcionalidad completa de edición
* Permitir eliminar municipios específicos
* Validación de datos más robusta
* Interfaz más amigable

## 👩‍💻 Autor

Valery Montes

---

⭐ Si este proyecto te resulta útil, ¡no olvides darle una estrella en GitHub!
