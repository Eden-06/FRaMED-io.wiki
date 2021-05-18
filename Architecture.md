# Architecture

The following diagram shows the components for the Framed.io editor.

![Components of FRaMED-io](https://raw.githubusercontent.com/wiki/Eden-06/FRaMED-io/images/Framed-io_Components.png)

* [Model](https://github.com/Eden-06/FRaMED-io/wiki/Business-Model) component - Contains a model of the [Compartment Role Object Metamodel (CROM)](https://github.com/Eden-06/CROM).
* [Pictogram](https://github.com/Eden-06/FRaMED-io/wiki/Pictogram) component - Business model independent view model for UML based diagrams.
* [Linker](https://github.com/Eden-06/FRaMED-io/blob/master/src/main/kotlin/io/framed/framework/linker/Linker.kt) component - Maintains the correspondence between the Business Model (Model) and the View Model (Pictogram).
* [Controller](https://github.com/Eden-06/FRaMED-io/blob/master/src/main/kotlin/io/framed/framework/ControllerManager.kt) component - Manages a Project, a instance of the business model, and the corresponding Linker.
* [Render](https://github.com/Eden-06/FRaMED-io/blob/master/src/main/kotlin/io/framed/framework/render/Renderer.kt) component - Renders instances of the Pictogram component into displayable HTML Components, that can be embedded in the remaining View component.
* [View](https://github.com/Eden-06/FRaMED-io/blob/master/src/main/kotlin/io/framed/framework/view/View.kt) component - Supplies view components and containers that are used to create the UI. The rendered ViewModel is integrated into these components.
* [Application](https://github.com/Eden-06/FRaMED-io/blob/master/src/main/kotlin/io/framed/framework/view/Application.kt) - Main application functions of the editor. It maintains the current Controller and creates the user interface from the View and rendered View Model components.
