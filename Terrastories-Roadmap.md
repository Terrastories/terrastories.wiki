Updated on August 7, 2020.

_Please see our [Vision Statement](https://github.com/Terrastories/terrastories/wiki/Vision-Statement) to get a big picture sense of where we're heading as well._

**Note**: some of this work is fully scoped out and described in Github Issues, some of it is WIP (work in progress), and some projects are only in a conceptual phase. 
If you are interested in contributing to one of these projects but can't find any relevant issues, please [get in touch with us](https://github.com/Terrastories/terrastories/wiki/Join-the-conversation!)!

Current priority (mission-critical or help wanted) issues are **bolded**.

# Short term

_These are projects currently being worked on, or in the queue_

### **Bug Squashing: see issues in Project [here](https://github.com/Terrastories/terrastories/projects/3)**

### UX/UI

* Improving the UI and design of the Administrate views 
* Improving the presentation of Place marker popups (and enabling the user to enlarge the content to full screen) [350](https://github.com/Terrastories/terrastories/issues/350)
* Adding a new feature called a curriculum builder enabling users to create their own story lists (_Issues 409-413_)
* Make it possible to add media content hosted elsewhere (ie YouTube, Vimeo) as an embed [404](https://github.com/Terrastories/terrastories/issues/404)
* Add ability to delete media when uploaded [229](https://github.com/Terrastories/terrastories/issues/229)

### Back end

* ~~Make it possible to switch between online and "Field Kit" (offline) mode~~
* **Resolve database / media asset persistence issues** (please get in touch with @rudokemper)
* Create a more user-friendly "please wait, Terrastories is loading" screen when the app is still initializing (some work/documentation on this closed issue here [69](https://github.com/Terrastories/terrastories/issues/69))
* Envision and create compatibility between Terrastories and Terraso (platform for integrative landscape management)
* Resolving a set of issues/bugs with the importer:
  * Allow rows without media attachment to upload [476](https://github.com/Terrastories/terrastories/issues/476)
  * Ensure that duplicate items cannot be added using the importer [224](https://github.com/Terrastories/terrastories/issues/224)
  * Make errors visible when the importer fails [268](https://github.com/Terrastories/terrastories/issues/268)
  * Document CSV importer format in Administrate [420](https://github.com/Terrastories/terrastories/issues/420)

### Map

* Refactoring place markers (currently HTML/CSS) to be sprites on the map [348](https://github.com/Terrastories/terrastories/issues/348)
* Add minimap and navigation controls to "Field Kit" (offline) mode [448](https://github.com/Terrastories/terrastories/issues/448), [447](https://github.com/Terrastories/terrastories/issues/447)

# Medium term

_These are projects that are relatively scoped out, and/or written up in tickets but not yet claimed or planned for development_

### UX/UI 

* Add coach marks / overlay for first load of the map [347](https://github.com/Terrastories/terrastories/issues/347)
* Create a theme class to allow admin to make changes to color scheme and core image assets (logos, background) [351](https://github.com/Terrastories/terrastories/issues/351) ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
  * Set map extent and default zoom level / location via the Theme class ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Make it possible to add PDFs to Story cards [403](https://github.com/Terrastories/terrastories/issues/403)
* Make it possible to play an audio file when opening a place marker [401](https://github.com/Terrastories/terrastories/issues/401), [402](https://github.com/Terrastories/terrastories/issues/402)
* Implementing a new sidebar UI (as per this wireframe for [Desktop](https://drive.google.com/file/d/1rYXKAbidpudB-MXoOBceDVJmQ5vSu2ah/view?usp=sharing) and [Mobile](https://drive.google.com/file/d/104FZFtimivx4owGbghW7q-tNWaISCgL8/view?usp=sharing))
* Add visual "seen" cue to show which markers have been opened and which videos played [217](https://github.com/Terrastories/terrastories/issues/217)
* Allow admin to set the different Filter categories ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))

### Back end

* Complete tests coverage [Project](https://github.com/Terrastories/terrastories/projects/9)
* Add ability to export / backup data and assets via Administrate / UI ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Granular user permissions, making it possible to set the restricted stories per username ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))

### Map

* Add a map legend [174](https://github.com/Terrastories/terrastories/issues/174)
* Modify rotate button to allow switching between North and orientation defined by user [169](https://github.com/Terrastories/terrastories/issues/169)
* Adding font glyphs and sprites [205](https://github.com/Terrastories/terrastories/issues/205)
* In addition to storied Place markers, add storied Place polygons to the map ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))

### Demo

* Set up a "real life" community demo on Azure or AWS

# Long term 

_These are ideas yet to be fully schematized, but a sense of where things are headed. The ideas can be individually scoped for a build-a-thon or seed funding_

* Complete redesign of Editor/admin back end UX/UI, with more of the core adding/editing functionality taking place directly on the map view (for example, adding points on the map, and editing stories) ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Toggling between multiple layers / maps
* Compatibility with other mission-aligned applications such as Mapeo and Mapeo Mobile
* Different database solutions, such as for sharing between instances (such as p2p), or integration with cloud platforms 
* Mobile application version of Terrastories
* "Elder in your pocket" geofencing notifications when you come in proximity to a place and want to hear the story
* Create or decide upon a better FOSS license ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))