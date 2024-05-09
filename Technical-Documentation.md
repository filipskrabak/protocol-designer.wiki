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
- [D3.js](https://d3js.org/) is used for visualization (building SVG, encapsulation tree)

### Models (contracts)

#### Protocol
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

#### Field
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

#### FieldOption
```
export interface FieldOption {
  name: string;
  value: number;
  used_for_encapsulation?: boolean; // used to indicate if this field option is used for encapsulation
}
```

Describes a single value inside of a field. This can be for example value 80 as a source port inside the HTTP protocol. 

#### EncapsulatedProtocol
```
export interface EncapsulatedProtocol {
  id: typeof v4;
  protocol: Protocol;
  used_for_encapsulation_fields: Field[];
}
```

Describes a protocol encapsulation, which as its own ID served from the API.

#### User
```
export interface User {
  id: number;
  email: string;
  name: string;
}
```
Describes a single user along with their email and a username. 


#### FloatingFieldWindow
```
export interface FloatingFieldWindow {
  show: boolean;
  x: number;
  y: number;
  field: Field;
}
```

This model is used for showing the context menu when a user right-clicks on a protocol field.

#### Notification
```
export interface Notification {
  message: string;
  timeout: number; // in ms
  color: string;
  icon: string;
}
```

This model is used for notifications, which be invoked from any point in the application. 

### Components
In this section, all custom Vue components that are used in this application are explained, starting with main components.

#### ProtocolUpload.vue
This component handles the uploading of the protocol SVG, and the creation of a new project. It is a "home page" for the logged in users.
When creating a new project, a default empty protocol from ```/protocols/default.svg``` is loaded.

#### ProtocolViewer.vue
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

#### ProtocolProperties.vue
This relatively simple component is just a form, to which a user can enter protocol details. It is using data from `protocolStore`. `save()` method reinitializes the protocol.

#### ProtocolEncapsulation.vue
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

#### breadcrumbs/EncapsulationVisualization.vue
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
#### breadcrumbs/ProtocolBreadcrumbs.vue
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
#### modals/SettingsModal.vue

This modal component handles the display of user settings. Invidual settings are split into tabs, which are located in: `modals/settingstabs/`, for example: `modals/settingstabs/GeneticTab.vue`

This component only contains the logic behind the dialog and reinitializing the protocol when user saves their settings. 

#### modals/LibraryModal.vue
This modal component handles the display of available protocols to the user. It shows a table of protocols which are saved on the server. The user can load or delete them. 

#### modals/FieldEncapsulateModal.vue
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

#### modals/FieldEditModal.vue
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

#### modals/FieldDeleteModal.vue
This component handles deleting a single field from the protocol. This action is invoked from a context menu. It shows a confirmation dialog. The delete function itself is handled by `protocolStore`.

#### modals/EncapsulationMultipleSelectModal.vue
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
### Stores
