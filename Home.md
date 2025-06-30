This project is a C++ plugin, for the Computree framework, designed for 3D point cloud processing. Here's a high-level overview of its capabilities:

* 3D Volumetric Grid Generation: It can create 3D grids from input point clouds and their associated normal vectors. This process uses a ray-tracing approach (Woo's algorithm) to populate the grid, likely representing density or occupancy.
* Grid Filtering Operations: The plugin offers several methods to filter these generated 3D grids, including:
  * Filtering based on local neighborhood values (e.g., keeping local maxima).
  * Filtering using a fixed threshold to remove low-value cells.
  * Filtering based on a ratio. It corresponds to the sum of ray intersection in the the direction of the point's normal divided by the sum of ray intersections in the opposite direction. If the ratio is below both direction are filtered but if not only the direction with the low sum is fitered.
* Feature Extraction via Active Contours: A key feature is the ability to extract characteristic curves or "snakes" from the 3D grids. This is achieved using an active contour model, which is useful for identifying and delineating linear or volumetric features within the point cloud data, such as tree trunks or branches.
* Modular, Step-Based Workflow: The plugin adheres to a step-based processing paradigm, where each distinct operation (grid creation, filtering, curve extraction) is implemented as an individual "step." Users can chain these steps together to create custom processing workflows.
Technical Foundation:
  * Built using C++ and the Qt framework (for plugin architecture and UI elements).
  * Integrates with the Computree framework as its host environment.
  * Utilizes Eigen for linear algebra operations.
Employs multithreading (e.g., std::thread) for performance optimization in computationally intensive tasks like grid generation.
