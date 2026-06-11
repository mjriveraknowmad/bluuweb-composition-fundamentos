# composition api fundamentos

Créditos:
Curso de Vue https://www.udemy.com/course/curso-vue

Puntos Clave de este proyecto del curso:

1. Composition API 🎯
    - El proyecto utiliza la Composition API de Vue 3 (no Options API)
    - Uso de ref() para reactividad
    - Estructura moderna y enfoque funcional

2. Composables Personalizados 🔧
    - useContador - Composable para manejar un contador (aumentar/disminuir)
    - useFetch - Composable reutilizable para obtener datos de APIs
    - Concepto de "lógica extraída" y reutilizable

3. Vue Router 4 🗺️
    - Enrutamiento básico con rutas estáticas (/, /about, /contador, /paises)
    - Rutas dinámicas - Parámetros en URL (/paises/:nombre)
    - Lazy Loading (Code Splitting) - Importación dinámica de componentes para optimizar el bundle
    - router-link para navegación entre vistas
    - router-view como punto de montaje

4. Ciclo de Vida ⏱️
    - onMounted() - Hook de vida para ejecutar lógica cuando el componente se monta
    - Caso de uso: cargar datos de APIs

5. Consumo de APIs 📡
    - Fetch nativo de JavaScript
    - Manejo de promesas con async/await
    - Manejo básico de errores con try/catch

6. Componentes Reutilizables 🧩
    - Estructura de componentes modulares (Btn, Titulo, HelloWorld)
    - Props para pasar datos a componentes hijos

7. Manejo de Estado Local 💾
    - Reactividad con ref() sin necesidad de Vuex para lógica simple
    - Preparación para escalabilidad con Vuex (ya incluido en dependencias)

8. Estructura Modular
    - Separación clara: views/ (páginas), components/ (componentes reutilizables), hooks/ (lógica)
    - Pattern profesional de organización de código


## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
