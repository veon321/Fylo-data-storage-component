# Frontend Mentor - Fylo data storage component solution

This is a clean, responsive, and modern solution to the Fylo data storage component challenge on Frontend Mentor.

## Links

- Solution URL: [https://github.com/veon321/Fylo-data-storage-component](https://github.com/veon321/Fylo-data-storage-component)
- Live Site URL: [https://veon321.github.io/Fylo-data-storage-component/](https://veon321.github.io/Fylo-data-storage-component/)

## Built with

- **Semantic HTML5 markup:** Structured using appropriate landmark elements (`<main>`) and specialized sectioning blocks (`<section>`) to logically separate the interactive control panel from the data visualization metrics, maximizing WCAG compliance.
- **CSS Custom Properties (Variables):** Implemented for centralized token management, governing the application's design tokens including custom functional gradients and neutral deep-space blues.
- **Flexbox Layout Engine:** Employed across both macro and micro levels to govern coordinate centering for the primary dashboard viewport, layout distribution between panels, and alignment of control states.
- **Advanced Border Manipulation:** Leveraged explicit border-geometry constraints on pseudo-elements to programmatically render vector shapes (the tooltip triangle indicators) directly within the rendering pipeline.
- **Responsive Fluid Design:** Engineered using structural flex-direction transitions and multi-axis translation formulas to guarantee layout re-flow across mobile and desktop boundaries.

## Features

- **Linear-Gradient Data Emulation:** Implemented a continuous linear CSS gradient mask across the progress fill track, paired with precise width mapping to visually represent current storage data saturation.
- **Absolute Overlay Tooltip Architecture:** Utilizes robust absolute positioning matrices (`position: absolute`) anchored to parent coordinate spaces to float the data metrics bubble above the component grid, avoiding document flow fragmentation.
- **Pseudo-Element Geometry Generation:** Employs the `::after` virtual node pipeline to seamlessly construct and attach the bottom directional indicator on the storage tooltip using zero-width border-clipping vectors.
- **Responsive Layout Re-Anchoring:** Shifts the macro layout structure seamlessly from a horizontal split-panel system into a stacked vertical presentation on narrower viewports via non-destructive CSS Media Queries.
- **Asymmetrical Corner Masking:** Applies distinct, high-value corner radii (`border-radius`) to the branding panel, matching strict design guidelines and establishing a playful, tech-forward aesthetic.
