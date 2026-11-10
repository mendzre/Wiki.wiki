## Background

- cuando trabajamos con testing en proyectos React es bien comun tener que configurar renders con mocked Providers para que funcionen correctamente y naturalmente como funcionaria en un navegador.
- tambien, es bastante comun tener componentes que necesitan de algunos providers, mientras que otros no, y en ocasiones combinaciones de varios.
- lo que nos lleva a terminar con miles de utilidades como renderWithStore o renderWithRouter que las mismas documentaciones oficiales de las tecnologias recomiendan (eg. Redux, Tanstack Router), y nuestro test setup luce asi

[imagen de haduken de if/elses]

La libreria RTL (React Testing Library) nos da la posibilidad de realizar algo llamado Custom Render donde podemos extender la funciones de renderizado de componentes y hooks, aqui podemos centralizar el renderizado con providers, sus valores por defectos y su manipulación para casos especificos. Vease https://testing-library.com/docs/react-testing-library/setup/#custom-render para más información.