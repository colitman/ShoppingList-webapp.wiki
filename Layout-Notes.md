# General page layout
Layout consists of the following major parts:
* `<body>` element. May have additional helper classes, such as: `.sl-auth-page`
  * `.sl-page` - the entire page
    * `nav` - top navigation bar = header
    * `.sl-main-content` - main page content
    * `footer` - page footer
      * `.alert-*` - alerts
  * `.sl-modals` - block that contains various modals for operational needs
    * `.sl-modal` - an  import (`<c:import>`) of a separate modal
  * `.sl-snippets` - block that contains various snippets for operational needs
    * `.sl-snippet` - an  import (`<c:import>`) of a separate snippet