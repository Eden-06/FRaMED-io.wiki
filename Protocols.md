# Protocols of the meetings

## 17.07.2018

* Create an UML class diagram editor with the following functionality
    * [x] Create and remove classes
    * [x] Permit adding and removing of attributes to classes
    * [ ] Allow adding and removing of inheritance relations between classes
    * [ ] Allow adding and removing of associations between classes
    * [ ] Associations have a name and two multiplicity constraints at each end, whereas each is editable
    * [x] Permit adding and removing of packages, which lists the classes it contains
    * [x] Allow the editor to step in to "packages", where classes, packages, inheritance, and associations can be added and removed
    * [ ] Optionally, check inputs to names, multiplicities and attributes for correctness
* Think about useful user interactions for the editor
* Refine your architecture to support modular development
    
## 24.07.2018

### Notes

* presentation of new UML features
* analyzing possible future requirements (see page "Requirements")
  * "flat" and "deep" model representation 
  * file handling (save, load, export, esp. PDF)
  * templates for "core models" as adaptation starting point -> base for new models (instead of greenfield approach)
  * model views: different (graphical) representations for the same underlying model -> no different data; defined by the users' needs
  * metadata for models and views
  * separation of CROM and BROS feature sets for model creation
  * IDE comfort features (error highlighting, auto-completion, minimap)
  * general server usability
* introduction into BROS and its concepts (with mapping on new requirements)
* user interface analysis
  * view management
  * structure tree for already available elements (?) -> creating views needs selectable elements
  * minimal toolbox for new elements
  * configuration hidden via sidebar or right-click
  * creating new elements via left-click on existing elements
  * fixed background grid

### Todos (2-3 weeks)
* complete previous todos
* extending the functionality of the UML editor, part I
  * relationships
    * [x] different types
    * [x] names, multiplicities
    * [x] directed and undirected
    * [ ] drag-drop of anchor points
  * entities
    * [ ] different types
  * configuration
    * [ ] change element type at runtime
    * [x] (graphically hidden) data within elements

## 07.08.2018

### Notes

* presentation of new UML features
* another introduction into BROS
* feasibility talk about:
  * reuse of elements in different views
  * cutting lines
  * background: fixed, zoom, snap of elements, infinite size

### Todos (1-3 weeks)
* previous todos:
  * [ ] drag-drop of relationship anchor points
  * [ ] creating a relationship type at runtime
  * [ ] editable multiplicity with suggested presets
* extending the functionality of the UML editor, part II
  * general
    * [ ] element type change at runtime
    * [ ] suggest presets when creating new elements
    * [ ] multi-selection of elements
      * [ ] drag-drop
      * [ ] editing of shared property fields
    * [ ] drag-drop of elements into another element (e.g., class into package)
      * [ ] (_bonus_) flat representation support with package resizing
    * [ ] metadata for root diagram
  * relationships
    * [ ] properties available in the sidebar
    * [ ] change relationship source and target at runtime, incl. "swap" button
    * [ ] relationship labels (name, multipl.) above or to the right of the line, able to be moved by the user
    * [ ] (_brainstorming_) small arcs at edge overlap