# Angular A-Frame Boilerplate

A boilerplate for creating immersive WebVR scenes using [A-Frame](https://aframe.io/) and [AngularJS](https://angularjs.org/). This starter template combines A-Frame's powerful WebVR capabilities with Angular's component-based architecture.

## About A-Frame

[A-Frame](https://aframe.io/) is a web framework for building 3D and VR experiences using HTML. It's built on top of Three.js and WebGL, providing an easy-to-use entity-component-system (ECS) architecture that makes 3D development accessible to developers of all skill levels.

## Prerequisites

- **Node.js** (v4 or higher) and **npm**
- A modern web browser with WebVR support (Chrome, Firefox, or Edge) for VR features
- For VR headset testing: A compatible VR headset (Oculus Rift, HTC Vive, Google Cardboard, etc.)

### Install Node.js

**Mac OS X** (using [Homebrew](http://brew.sh/)):
```bash
brew install node
```

**Windows or other platforms:**
Download from [nodejs.org](https://nodejs.org/)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/ChenReuven/AframeAngularBolierplate.git
cd AframeAngularBolierplate
```

2. Install dependencies:
```bash
npm install
```

## Project Structure

```
.
├── index.html                 # Main HTML entry point
├── app.js                     # Angular app module initialization
├── package.json               # Project dependencies and scripts
├── components/                # Angular components directory
│   ├── components.js          # Components module definition
│   └── HelloWorld/            # Example component
│       ├── helloWorldComponent.js
│       └── helloWorld.html    # A-Frame scene template
└── LICENSE                    # MIT License
```

## Local Development

Start the development server with live-reload:

```bash
npm start
```

This will:
- Launch a local server on `http://localhost:3000`
- Open the project in your default browser
- Automatically reload when you make changes

## Creating Your First VR Scene

The boilerplate includes an example scene with 3D objects. Here's how to customize it:

### 1. Edit the HelloWorld Scene

Modify `components/HelloWorld/helloWorld.html` to add or remove A-Frame entities:

```html
<a-scene>
    <!-- Add your 3D objects here -->
    <a-sphere position="0 1.25 -1" radius="1.25" color="#EF2D5E"></a-sphere>
    <a-cube position="-1 0.5 1" rotation="0 45 0" width="1" height="1" depth="1" color="#4CC3D9"></a-cube>
    <a-plane rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
    <a-sky color="#ECECEC"></a-sky>
</a-scene>
```

### 2. Common A-Frame Entities

- **`<a-scene>`** - Container for all entities in your VR scene
- **`<a-sphere>`** - 3D sphere
- **`<a-box>` or `<a-cube>`** - 3D cube
- **`<a-cylinder>`** - 3D cylinder
- **`<a-plane>`** - Flat 2D plane
- **`<a-sky>`** - 360° background
- **`<a-camera>`** - User viewpoint
- **`<a-light>`** - Scene lighting

### 3. Creating a New Component

To create a new A-Frame component:

1. Create a new folder in `components/`:
```bash
mkdir components/MyComponent
```

2. Create the component JavaScript file (`components/MyComponent/myComponent.js`):
```javascript
angular.module('components')
.component('myComponent', {
    restrict: 'EA',
    scope: {},
    templateUrl: 'components/MyComponent/myComponent.html'
});
```

3. Create the template file (`components/MyComponent/myComponent.html`):
```html
<a-scene>
    <!-- Your A-Frame entities here -->
</a-scene>
```

4. Add a script reference in `index.html`:
```html
<script src="components/MyComponent/myComponent.js"></script>
```

5. Use the component in `index.html`:
```html
<my-component></my-component>
```

## Deployment

Deploy to GitHub Pages:

```bash
npm run deploy
```

This command uses `ghpages` to automatically build and deploy your project to the `gh-pages` branch.

## Learning Resources

- [A-Frame Documentation](https://aframe.io/docs/)
- [A-Frame Examples](https://aframe.io/examples/)
- [Three.js Documentation](https://threejs.org/docs/)
- [AngularJS Guide](https://docs.angularjs.org/guide)
- [WebVR API](https://immersive-web.github.io/webvr/)

## Tips for VR Development

- Test on actual VR hardware when possible
- Use the A-Frame Inspector (press `<ctrl> + <alt> + i`) to debug scenes
- Keep performance in mind: optimize meshes and textures
- Use `a-camera` with movement controls for better UX
- Consider adding audio for immersive experiences

## Browser Support

- **Desktop VR**: Chrome, Firefox, Edge (with VR headset)
- **Mobile VR**: Chrome and Firefox on Android (with Cardboard or compatible headset)
- **Desktop/Laptop**: All modern browsers (even without VR headset for testing)

## License

This project is free software and is distributed under the [MIT License](LICENSE).

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## Questions or Issues?

If you encounter any issues or have questions, please check the [A-Frame documentation](https://aframe.io/docs/) or open an issue on GitHub.
