## Portfolio Model, Front End
The **Portfolio** model on the front end is an extremely loosely associated list of various classes that represent portfolio sections. Each section has a list of sub-items.

### Sections
The about-me, industry-equivalency, projects, education, skills components are portfolio sections. Each section contains a list of entries. For example, the education section would contain a list of objects. These education items have variables for university, graduation, major, minor, and degree. This allows each section to have multiple entries.

### Extensibility
Sections may be freely added to, or removed, from the model according to what is required, without affecting the **Portfolio**'s maintainability. This can be done during **Portfolio** creation by adding new section classes to the **Portfolio** portfolioSections list.