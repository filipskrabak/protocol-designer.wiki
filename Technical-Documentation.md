# Technical documentation

## Contents
1. Front-end (Vue.js)

2. Back-end (FastAPI)

3. Database (PostgreSQL)

## 1. Front-end (Vue.js)
The front-end of this application if written in TypeScript using Vue.js framework. 

### External Documentation
- [Vuetify](https://vuetifyjs.com/en/) is used as a component library.
- [Pinia](https://pinia.vuejs.org/) stores are used for state management
- [Vue Router](https://router.vuejs.org/) is used for Vue.js routing
- [Vite](https://vitejs.dev/) is used as a development server
- [Nginx](https://www.nginx.com/) is used as a production server

### Components
In this section, all custom Vue components that are used in this application are explained, starting with main components.

#### ProtocolUpload
This component handles the uploading of the protocol SVG, and the creation of a new project. It is a "home page" for the logged in users.
When creating a new project, a default empty protocol from ```/protocols/default.svg``` is loaded.

#### ProtocolViewer
This component is the main component for editing the protocol SVG. It contains the root element for the SVG, the div with id="svgWrapper". 

When the component is mounted, it tries to load a protocol from protocolRenderStore. 

```
onMounted(async () => {
  if (svgWrapper.value) {
    protocolRenderStore.svgWrapper = svgWrapper.value;
  }

  protocolRenderStore.loading = true;
  await protocolRenderStore.initializeProtocolRaw();
  protocolRenderStore.loading = false;
});
```


It also watches for changes in protocol, so that when a change occurs it also calls API for encapsulation data. 

#### ProtocolProperties
This relatively simple component is just a form, to which a user can enter protocol details. 

 


