# Contents
1. [Front-end (Vue.js)](#1-front-end-vuejs)

2. [Back-end (FastAPI)](#2-back-end-fastapi)

3. [Database (PostgreSQL)](#3-database-postgresql)

# 1. Front-end (Vue.js)
The front-end of this application if written in TypeScript using Vue.js framework. 

## External Documentation
- [Vuetify](https://vuetifyjs.com/en/) is used as a component library.
- [Pinia](https://pinia.vuejs.org/) stores are used for state management
- [Vue Router](https://router.vuejs.org/) is used for Vue.js routing
- [Vite](https://vitejs.dev/) is used as a development server
- [Nginx](https://www.nginx.com/) is used as a production server
- [D3.js](https://d3js.org/) is used for visualization (building SVG, encapsulation tree)

## Models (contracts)

### Protocol
```
export interface Protocol {
  id: typeof v4;
  name: string;
  author: string;
  description: string;
  version: string;
  updated_at: string; // timestamp
  created_at: string; // timestamp
  fields: Field[];
}
```
This model describes the protocol as a whole. It is used in every context where the application works with a protocol.

### Field
```
export interface Field {
  field_options: FieldOption[];
  length: number;
  max_length: number;
  is_variable_length: boolean;
  endian: Endian;
  display_name: string;
  id: string;
  description: string;
  encapsulate: boolean; // used to indicate if this protocol contains a child protocol
}
```

This model describes a single field in a protocol. This is used in [Protocol](#protocol) model.

- **Encapsulate** indicates whether this field contains encapsulated protocols

### FieldOption
```
export interface FieldOption {
  name: string;
  value: number;
  used_for_encapsulation?: boolean; // used to indicate if this field option is used for encapsulation
}
```

Describes a single value inside of a field. This can be for example value 80 as a source port inside the HTTP protocol. 

### EncapsulatedProtocol
```
export interface EncapsulatedProtocol {
  id: typeof v4;
  protocol: Protocol;
  used_for_encapsulation_fields: Field[];
}
```

Describes a protocol encapsulation, which as its own ID served from the API.

### User
```
export interface User {
  id: number;
  email: string;
  name: string;
}
```
Describes a single user along with their email and a username. 


### FloatingFieldWindow
```
export interface FloatingFieldWindow {
  show: boolean;
  x: number;
  y: number;
  field: Field;
}
```

This model is used for showing the context menu when a user right-clicks on a protocol field.

### Notification
```
export interface Notification {
  message: string;
  timeout: number; // in ms
  color: string;
  icon: string;
}
```

This model is used for notifications, which be invoked from any point in the application. 

## Components
In this section, all custom Vue components that are used in this application are explained, starting with main components.

### ProtocolUpload.vue
This component handles the uploading of the protocol SVG, and the creation of a new project. It is a "home page" for the logged in users.
When creating a new project, a default empty protocol from ```/protocols/default.svg``` is loaded.

### ProtocolViewer.vue
This component is the main component for editing the protocol SVG. It contains the root element for the SVG, the div with `id="svgWrapper"`. 

When the component is mounted, it tries to load a protocol from `protocolRenderStore`. 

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

### ProtocolProperties.vue
This relatively simple component is just a form, to which a user can enter protocol details. It is using data from `protocolStore`. `save()` method reinitializes the protocol.

### ProtocolEncapsulation.vue
This compoenent handles setting the data field, which is indicated as `encapsulate` boolean inside the field. 

```
function saveFieldToEncapsulate() {
  // Save encapsulated flag

  protocolStore.protocol.fields.forEach((field) => {
    if (field.id === fieldToEncapsulate.value) {
      field.encapsulate = true;
    } else {
      field.encapsulate = false;
    }
  });

  protocolRenderStore.initialize();

  ...
}
```

It also handles setting which protocols are encapsulated inside the data field. Then, inside the individual protocols you can set the fields and field options which are used for encapsulation.
There are a few computed properties, which are used to transform data to the format required by Vuetify components. There is also a watcher that watches for changes in protocol, so that the data can be updated.

### breadcrumbs/EncapsulationVisualization.vue
This component handles the visualization of the protocol tree, which is built on the back-end.
There are also some models defined which are used only in this component. They are used to represent the data retrieved from the API, and also to transform it from `parent` to `child` format the D3.js visualization requires. This component contains the function to perform this transformation `mapProtocolTreeToTreeItem(parentProtocolTreeNode: ParentProtocolTreeNode)`.

```
interface TreeItem {
  name: string;
  label: string;
  children: TreeItem[] | ParentProtocolTreeNode[];
}

interface ParentProtocolTreeNode extends Protocol {
  parents: ParentProtocolTreeNode[];
}
```

Some code in this document (regarding building the visualization tree) has been taken from D3.js documentation.

### breadcrumbs/ProtocolBreadcrumbs.vue
This component handles the display of breadcrumbs when navigating through the protocol stack. 

It also defines this interface (model) which is used for breadcrumb items:

```
interface BreadcrumbItem {
  title: string;
  protocols: Protocol[];
  disabled?: boolean;
}
```

When a user clicks on a breadcrumb, the function `onBreadcrumbClick(item: BreadcrumbItem)` handles it. When there are multiple protocols in a single breadcrumb (on the same layer), a modal is shown to the user and then the result is propagated inside the `currentItem` ref variable.

```
async function onBreadcrumbClick(item: BreadcrumbItem) {
  if (item.protocols.length == 1) {
    const protocol = item.protocols[0];
    await router.push({ path: "/protocols/" + protocol.id });

    protocolRenderStore.rawProtocolData = "";
    await protocolRenderStore.initializeProtocolRaw();
    dialog.value = false;
  } else {
    currentItem.value = item;
    dialog.value = true;
  }
}
```
### modals/SettingsModal.vue

This modal component handles the display of user settings. Invidual settings are split into tabs, which are located in: `modals/settingstabs/`, for example: `modals/settingstabs/GeneticTab.vue`

This component only contains the logic behind the dialog and reinitializing the protocol when user saves their settings. 

### modals/LibraryModal.vue
This modal component handles the display of available protocols to the user. It shows a table of protocols which are saved on the server. The user can load or delete them. 

### modals/FieldEncapsulateModal.vue
This modal component is displayed when a user clicks on the `data` field inside the protocol, which should contain child (encapsulated) protocols. It shows all of the encapsulated protocols and an option to jump to them. 

When a protocol is selected, it gets loaded and the user is now able to edit it.


Code for loading the encapsulated protocol:
```
async function selectProtocol(protocol: Protocol) {
  protocolStore.uploaded = true;
  protocolStore.protocol = _.cloneDeep(protocol);

  await router.push({ path: "/protocols/" + protocol.id });

  protocolRenderStore.rawProtocolData = "";
  await protocolRenderStore.initializeProtocolRaw();

  protocolRenderStore.fieldEncapsulateModal = false;

  notificationStore.showNotification({
    message: `Protocol ${protocol.name} has been loaded`,
    timeout: 3000,
    color: "success",
    icon: "mdi-check",
  });
}
```

### modals/FieldEditModal.vue
This component is a dialog with two tabs. The first tab is the `Field` tab, which contains some properties of the field which the user can edit. The second is the `Options` tab which defines the values the field can acquire. 

It contains a form with validation rules that user can fill in. 
The length should be a positive number, unless variable length is chosen. Then both lengths (min and max) can be 0, if it is not defined. 

Rules are defined as follows:

```
let maximumLengthRules = [
  (v: number) => v === 0 || !!v || "Maximum length is required",
  (v: number) => v >= 0 || "Maximum length must be a positive number",
  // Must be equal or greater than minimum length
  (v: number) =>
    v >= protocolStore.editingField.length ||
    "Maximum length must be equal or greater than minimum length",
];
```

Tab components are located in `modals/fieldedittabs/`
Currently, there are two tabs:
- `modals/fieldedittabs/FieldTab.vue`
- `modals/fieldedittabs/OptionTab.vue`

### modals/FieldDeleteModal.vue
This component handles deleting a single field from the protocol. This action is invoked from a context menu. It shows a confirmation dialog. The delete function itself is handled by `protocolStore`.

### modals/EncapsulationMultipleSelectModal.vue
This reusable component is used within the encapsulation tab in protocol viewer. It shows a modal windows which display a multiple select from which a user can choose desired items. The point of this component is to reduce repeated code and to seamlessly create a better solution UX wise in the future. 

It accepts following props:

```
const props = defineProps<{
  showModal: boolean;
  modalTitle: string;
  items: { value: string | number; title: string }[];
  alreadySelected: string[] | number[];
}>();
```

When the user clicks on the save button, `save` with selected items is emitted.

```
// Send info about the modal to the parent component
const dialog = computed({
  get: () => props.showModal,
  set: (value: boolean) => {
    // Emit ONLY the selected items to the parent component
    emit("save", selectedItems.value);
  },
});
```

## Pages
This application also contains pages, which are very similar to components.

### index.vue
This page contains the wrapper code for the [ProtocolViewer](#protocolviewervue) component (tabs code).

### login.vue
This page is shown as the landing page for non-logged in users. It contains the login form and it calls [AuthStore](#authstore) methods for logging in.

### register.vue 
This page enables users to register. Just like the login page, it contains the form with validation. It also calls methods from the [AuthStore](#authstore).

### upload.vue
This is the landing page for the logged in users. Its purpose is to be a wrapper around the [ProtocolUpload](#protocoluploadvue) component. It handles the loading state (skeleton).

## Layouts
This application contains two layouts:

- `default.vue` - default layout shown all the time to logged in users
- `guest.vue` - shown to non-logged in users

## Stores

Stores are used to manage the application's state. The stores also contain related methods to the data they store. 

### ProtocolStore
The `ProtocolStore` manages the following data:

```
state: () => ({
  protocol: {} as Protocol, // Current protocol
  encapsulatedProtocols: [] as EncapsulatedProtocol[], // list of protocols that are encapsulated
  editingField: {} as Field, // Currently editing
  editingFieldId: "", // Used to track which field is being edited to update it later
  uploaded: false, // is protocol uploaded?
  editingMode: EditingMode.Add as EditingMode, // Editing mode (enum) - definition below
  addFieldPosition: AddFieldPosition.End as AddFieldPosition, // where will the field be added - definition below
  addFieldPositionFieldId: "", // Used to track the field where the new field will be added
}),
```

```
export enum EditingMode {
  Add = "add",
  Edit = "edit",
}
export enum AddFieldPosition {
  Before = "before",
  After = "after",
  End = "end",
}
```

This store also contains the `saveEditingField()` method, which handles saving a field (it can be either an edit, or adding a field, based on the data above)

### ProtocolRenderStore
This store manages the SVG rendering itself, and manages its state. 

```
state: () => ({
  rawProtocolData: "", // contains the SVG element in raw string format
  svgWrapper: null as HTMLElement | null, // reference to wrapper element
  loading: false, // loading state of the UI

  // Stores
  protocolStore: useProtocolStore(),
  settingsStore: useSettingsStore(),
  notificationStore: useNotificationStore(),
  protocolLibraryStore: useProtocolLibraryStore(),

  fieldTooltip: {} as FloatingFieldWindow, // Tooltip data (per field)
  fieldContextMenu: {} as FloatingFieldWindow, // Context data (per field)

  // Modals
  fieldEditModal: ref(false),
  fieldDeleteModal: ref(false),
  fieldEncapsulateModal: ref(false),
}),
```

This store has also many methods which take care of building and rendering the svg.

Inner functions which take care of the rendering proccess:
- `renderSVG()` - Renders the SVG based on the protocolStore fields array. The whole SVG is re-rendered every time a field is added or edited. Metadata is also completely re-written!
- `renderScale()` - Renders the arrow and the text for the scale above the protocol header. Does take the pixels per bit and bits per row settings into account
- `setSvgSize()` - Sets the size of the svgWrapper based on the bounding box of the SVG
- `getMetadata()` - Handles the loading of metadata from the SVG into the protocolStore

These usually aren't called directly but via a wrapper functions. There are two:

- `initialize()` - renders a protocol based on data from `protocolStore`
- `initializeProtocolRaw()` - reads data from `rawProtocolData`, saves it to `protocolStore`, and then calls `initialize()`

This store also contains methods for exporting the protocol.

- `exportSVG()` - download the SVG
- `exportToP4()` - export to P4 and download the result

There are also some methods concerning the modals (editing or adding the field, and so on).

### ProtocolLibraryStore

```
// State
state: () => ({
  protocols: [] as Protocol[],
}),
```

Only stores the protocols inside the library. These protocols are loaded from API upon every page load. The fields are not loaded unless the protocol is loaded from the library by a user (they are saved in the SVG which is not fetched until that point).

This store also handles uploading the protocol to the API, downloading the protocols and deleting them. These functions are well-documented inside the code.

### AuthStore

```
// State
state: () => ({
  _authenticated: false,
  user: {} as User,
}),
```

This store's task is to handle the authentication. It contains the following methods:

- `login(email: string, password: string)` - tries to log in a user
- `register(email: string, name: string, password: string)` - tries to register a user
- `logout()` - logs out a user
- `isAuthenticated()` - returns true is user is authenticated

The code is not very interesting, as it contains only some API calls.

### SettingsStore
```
// State
state: () => ({
  bitsPerRow: 32,
  pixelsPerBit: 32,
  showScale: true,
  truncateVariableLengthFields: true,
}),
```

A very simple store to hold the state of the settings, which can be found under the cogwheel icon in the navigation bar.

### NotificationStore
```
// State
state: () => ({
  snackbar: false,
  notification: {} as Notification,
}),

// Actions
actions: {
  showNotification(notification: Notification) {
    this.notification = notification;
    this.snackbar = true;
  },
  closeNotification() {
    this.snackbar = false;
  },
},
```

This store only manages the state of the notification. This notification can be triggered from anywhere in the application, and it has been very useful throughout the development. The notification code itself is located in the layout `default.vue`
```
<v-snackbar
  v-model="notificationStore.snackbar"
  :timeout="notificationStore.notification.timeout"
  :color="notificationStore.notification.color"
>
  <v-icon
    class="mb-1"
    v-if="notificationStore.notification.icon"
    :icon="notificationStore.notification.icon"
  />

  {{ notificationStore.notification.message }}

  <template v-slot:actions>
    <v-btn variant="text" @click="notificationStore.snackbar = false">
      Close
    </v-btn>
  </template>
</v-snackbar>
```

# 2. Back-end (FastAPI)

The back-end is built on FastAPI, SQLAlchemy and Alembic. 

The database credentials, along with SECRET_KEY for auth are defined in the `docker-compose.yml` file.


## Swagger documentation

Swagger documentation for API with schemas and examples is [available online on SwaggerHub](https://app.swaggerhub.com/apis/FilipSkrabak/protocol-designer_api/1.0.0#/).

## Endpoints

Endpoints are handled in the `/endpoints` folder. 

### Users
- `POST /register` - create a user
- `POST /login` - login as a user
- `GET /users/current` - retrieves current user data from database
- `DELETE /users/{user_id}` - delete a user (currently unused in the front-end)

### Protocols
- `GET /protocols` - gets all protocols of a user
- `POST /protocols` - create a single protocol entry
- `GET /protocols/{protocol_id}` - retrieve information about a single protocol by id
- `PUT /protocols/{protocol_id}` - update a protocol by id
- `DELETE /protocols/{protocol_id}` - delete a protocol by id
- `POST /protocols/{protocol_id}/upload` - upload a protocol file (svg) to static folder

### Protocol Encapsulations
- `POST /protocol-encapsulations` - create an encapsulation (protocol id - parent pair)
- `GET /protocol-encapsualation/{protocol_id}` - get information about a single encapsulation by protocol id
- `PUT /protocol-encapsulations/{encapsulation_id}` - update protocol encapsulation data by its id
- `DELETE /protocol-encapsulations/{encapsulation_id}` - delete by its id
- `GET /protocol-encapsulations/{protocol_id}/breadcrumbs` - get encapsulation breadcrumbs for a protocol (creates an orderd array of protocols)
- `GET /protocol-encapsulations/{protocol_id}/tree` - creates an encapsulation tree (parent) for a protocol id

## CRUD

Endpoints and CRUD code have been separated in this application. The CRUD code is located in the `/crud` folder for each endpoint.

Some interesting code can be highlighted from `/crud/protocol_encapsulations.py`:

### Encapsulation tree creation
Creating a tree for encapsulation visualization is coded using recursion. This tree holds a references to its parent. The stop condition is when there are no more protocols found (HTTPException is raised and caught).

```
async def read_protocol_encapsulation_tree(protocol_id, db: Session):
    try:
        protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol_id).all()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol encapsulation for {protocol_id} not found")

    try:
        protocol = db.query(Protocol).filter(Protocol.id == protocol_id).one()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol {protocol_id} not found")

    protocol_tree = protocol.__dict__

    protocol_tree['parents'] = []

    for protocol_encapsulation in protocol_encapsulation_models:
        try:
            protocol_tree['parents'].append(await read_protocol_encapsulation_tree(protocol_encapsulation.parent_protocol_id, db))
        except HTTPException:
            pass
    return protocol_tree
```

### Breadcrumbs creation
The code below is responsible for creating an array of protocol breadcrumbs by traversing the database table by parent reference. This time its not using recursion but it's done iteratively.
```
async def read_protocol_encapsulation_breadcrumbs(protocol_id, db: Session) -> list[list[ProtocolOut]]:
    try:
        protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol_id).all()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol {protocol_id} not found")

    breadcrumbs = []

    current_breadcrumbs = []

    for protocol_encapsulation in protocol_encapsulation_models:
        current_breadcrumbs.append(protocol_encapsulation.parent_protocol)

    breadcrumbs.append(deepcopy(current_breadcrumbs))

    while breadcrumbs[-1]:
        current_breadcrumbs = []

        for protocol in breadcrumbs[-1]:
            try:
                protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol.id).all()
            except NoResultFound:
                break

            for protocol_encapsulation in protocol_encapsulation_models:
                if protocol_encapsulation.parent_protocol not in current_breadcrumbs:
                    current_breadcrumbs.append(protocol_encapsulation.parent_protocol)

        breadcrumbs.append(deepcopy(current_breadcrumbs))

    breadcrumbs.pop()

    return breadcrumbs
```

## Schemas and Models

Schemas can be found in the `/schemas.py` file. 
The models are located in `/models.py` file.

Documentation for these is not needed as they are self-explanatory.

## Authentication

Authentication in this project uses JWT (JSON Web Tokens)
The authentication code can be found in the `/auth` folder.

The `jwthandler.py` is responsible for creating an access token for the user. Email is used in the payload and the user is then searched for based on it. 

The `users.py` verifies the password and gets the user data. Is also has a function for validating a user (used for logging in).

## Migrations

For migrations, Alembic was chosen. The migrations can be found in the `/alembic/versions` folder.

# 3. Database (PostgreSQL)

PostgreSQL was chosen as the database for this project. It is a part of `docker-compose.yml` file, where the credentials can be defined. Currently, the database schema is as follows:

![ERD](ERD.svg)