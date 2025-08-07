# Landing Page - Tu Empresa

Una landing page moderna y responsiva desarrollada con Angular 19, Tailwind CSS y DaisyUI. Incluye efectos de fade-in, navegación suave y un diseño completamente adaptable.

## 🚀 Características

- ✅ **Angular 19** con SSR (Server-Side Rendering)
- ✅ **Tailwind CSS + DaisyUI** para estilos modernos
- ✅ **Completamente responsivo** para todos los dispositivos
- ✅ **Efectos de fade-in** con Intersection Observer API
- ✅ **Navegación suave** entre secciones
- ✅ **Iconos SVG integrados**
- ✅ **Optimizado para SEO**

## 📋 Secciones Incluidas

1. **Header/Navbar** - Navegación principal
2. **Hero Section** - Sección principal con call-to-action
3. **Services** - Tarjetas de servicios (6 servicios)
4. **About Us** - Información de la empresa
5. **Our Mission** - Misión y valores
6. **Gallery** - Carrusel de imágenes
7. **Our Projects** - Galería de proyectos
8. **Testimonials** - Testimonios de clientes
9. **Contact** - Formulario de contacto e información
10. **Footer** - Enlaces y redes sociales

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 19.2.15.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## 🌐 Despliegue en Netlify

### Método 1: Despliegue automático desde Git (Recomendado)

1. **Sube tu código a GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/tu-usuario/tu-repositorio.git
   git push -u origin main
   ```

2. **Conecta con Netlify:**
   - Ve a [netlify.com](https://netlify.com) y crea una cuenta
   - Haz clic en "New site from Git"
   - Conecta tu cuenta de GitHub/GitLab/Bitbucket
   - Selecciona tu repositorio

3. **Configuración de build:**
   - **Build command:** `npm run build`
   - **Publish directory:** `dist/angular-project/browser`
   - **Base directory:** (déjalo vacío)

### Método 2: Despliegue manual con Netlify CLI

1. **Instalar dependencias:**
   ```bash
   npm install
   ```

2. **Crear build de producción:**
   ```bash
   npm run build:prod
   ```

3. **Desplegar a Netlify:**
   ```bash
   # Despliegue de prueba
   npm run netlify:deploy
   
   # Despliegue a producción
   npm run netlify:deploy:prod
   ```

### Configuración incluida

- ✅ **netlify.toml** - Configuración optimizada para Angular
- ✅ **Redirects** - Manejo correcto de rutas SPA
- ✅ **Headers** - Optimización de caché
- ✅ **Scripts npm** - Comandos de despliegue listos

## 📱 Vista Previa Local

Para ver el proyecto localmente:

```bash
npm install
npm start
```

Visita `http://localhost:4200/`

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
