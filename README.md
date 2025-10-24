# A-Frame Angular Boilerplate

A boilerplate project for creating WebVR scenes using [A-Frame](https://aframe.io/) and [AngularJS](https://angularjs.org/). This starter template provides a component-based architecture for building immersive virtual reality experiences that run in web browsers.

## Features

- **A-Frame Integration**: Leverage A-Frame's entity-component system for building VR scenes
- **AngularJS Components**: Modular component-based architecture for better code organization
- **Live Development**: Hot-reloading development server powered by Budo
- **Easy Deployment**: Built-in GitHub Pages deployment support
- **WebVR Ready**: Create VR experiences that work across desktop, mobile, and VR headsets

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v4.0 or higher recommended)
- **npm** (comes with Node.js)

### Installing Node.js

**On Mac OS X:**

Using [Homebrew](http://brew.sh/):

```bash
brew install node
```

**On Linux:**

```bash
# Using apt (Debian/Ubuntu)
sudo apt-get install nodejs npm

# Using yum (Fedora/CentOS)
sudo yum install nodejs npm
```

**On Windows:**

Download and install from [nodejs.org](https://nodejs.org/)

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd AframeAngularBolierplate
```

2. Install dependencies:

```bash
npm install
```

## Usage

### Local Development

To start the development server with live reloading:

```bash
npm start
```

This will:
- Start a development server on port 3000
- Automatically open your default browser
- Watch for file changes and reload automatically

Visit `http://localhost:3000` to see your VR scene.

### Deployment

To deploy your project to GitHub Pages:

```bash
npm run deploy
```

## Project Structure

```
AframeAngularBolierplate/
├── components/              # Angular components
│   ├── components.js       # Components module definition
│   └── HelloWorld/         # Example component
│       ├── helloWorldComponent.js
│       └── helloWorld.html
├── app.js                  # Main Angular app module
├── index.html              # Entry point
├── package.json            # Project dependencies
├── LICENSE                 # MIT License
└── README.md              # This file
```

## Creating New Components

To create a new component:

1. Create a new folder in the `components/` directory:

```bash
mkdir components/MyComponent
```

2. Create the component definition file:

```javascript
// components/MyComponent/myComponent.js
angular.module('components')
  .component('myComponent', {
    restrict: 'EA',
    scope: {},
    templateUrl: 'components/MyComponent/myComponent.html'
  });
```

3. Create the template with A-Frame entities:

```html
<!-- components/MyComponent/myComponent.html -->
<a-scene>
  <!-- Your A-Frame entities here -->
  <a-box position="0 0.5 -3" color="#4CC3D9"></a-box>
  <a-sky color="#ECECEC"></a-sky>
</a-scene>
```

4. Include the component in `index.html`:

```html
<script src="components/MyComponent/myComponent.js"></script>
```

5. Use the component in your HTML:

```html
<my-component></my-component>
```

## Technologies Used

- **[A-Frame](https://aframe.io/)** - Web framework for building VR experiences
- **[AngularJS](https://angularjs.org/)** - JavaScript framework for web applications
- **[Budo](https://github.com/mattdesl/budo)** - Development server with live reloading
- **[ghpages](https://www.npmjs.com/package/ghpages)** - Deploy to GitHub Pages

## Browser Compatibility

This project works on:

- Desktop browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome for Android)
- VR headsets (Oculus Quest, HTC Vive, etc. via WebXR)

## Resources

- [A-Frame Documentation](https://aframe.io/docs/)
- [A-Frame School](https://aframe.io/aframe-school/)
- [AngularJS Documentation](https://docs.angularjs.org/)
- [WebVR Specification](https://webvr.info/)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This program is free software and is distributed under an [MIT License](LICENSE).

## Acknowledgments

- Built with [A-Frame](https://aframe.io/) by Mozilla
- Inspired by the WebVR community
