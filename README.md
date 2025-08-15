# Three.js Object Rendering

A learning project to demonstrate fundamental concepts of 3D web graphics using Three.js.

## Purpose

This project serves as:
1. An introduction to 3D graphics programming on the web
2. A demonstration of basic Three.js concepts including:
   - Scene setup
   - Camera configuration
   - Basic geometry creation
   - Materials and wireframe rendering
   - Orbit controls for user interaction
   - Responsive canvas handling

## Learning Objectives

- Understanding the basic Three.js scene structure
- Learning how to create and manipulate 3D objects
- Implementing camera controls
- Handling window resize events
- Working with animation loops
- Setting up a modern development environment with Vite

## Technical Implementation

The project demonstrates:
- Scene, Camera, and Renderer setup
- Creation of a basic geometry (cube)
- Wireframe material application
- Interactive orbital controls
- Responsive design principles
- Modern JavaScript modules

## Features

- Renders a green wireframe cube.
- Uses OrbitControls for interactive camera movement.
- Responsive canvas resizing.

## Prerequisites

- Node.js and npm installed.
- A local web server (recommended: [Vite](https://vitejs.dev/), [http-server](https://www.npmjs.com/package/http-server), etc.).

## Setup

1. **Clone or download this repository:**

   ```bash
   git clone <repository-url>
   cd Threejs
   ```

2. **Install dependencies:**

   ```bash
   npm install three
   npm install vite
   ```

3. **Create a package.json (if not exists):**

   ```bash
   npm init -y
   ```

4. **Add these scripts to package.json:**

   ```json
   {
     "scripts": {
       "dev": "vite",
       "build": "vite build",
       "preview": "vite preview"
     }
   }
   ```

5. **Create vite.config.js:**

   ```javascript
   export default {
     root: './',
     base: './'
   }
   ```

6. **Start the development server:**

   ```bash
   npm run dev
   ```

7. **Build for production:**

   ```bash
   npm run build
   ```

8. **Preview production build:**

   ```bash
   npm run preview
   ```

   The development server will usually start at:

   ```
   http://localhost:5173/
   ```

## Troubleshooting

- If you see module import errors, ensure you have installed all dependencies
- Check if the port 5173 is not in use by another application
- Clear browser cache if changes are not reflecting
- Make sure your Node.js version is 14.0.0 or higher

## File Structure

- `index.html` - Main HTML file, loads the canvas and script.
- `src/main.js` - Three.js logic for rendering and controls.
- `src/style.css` - Tailwind-based CSS for basic styling.
- `src/javascript.svg` - Favicon (optional).

## Usage

- Drag to rotate the cube.
- Scroll to zoom in/out.
- The canvas resizes automatically with the window.

## Customization

- Edit `src/main.js` to change geometry, materials, or add more objects.
- Update `src/style.css` for custom styles.

## License

MIT
