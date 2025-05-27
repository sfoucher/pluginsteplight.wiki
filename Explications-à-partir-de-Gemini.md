
## Code dependencies

It looks like you're working on a plugin, likely for the Computree framework, and want to identify its external dependencies. Based on the include statements in the provided files, here are the main dependencies that would be required to compile and run this pluginsteplight code:

1. **Computree Framework/SDK**:

* _Evidence_: Numerous includes like `ct_abstractstepplugin.h`, `ct_itemdrawable/ct_grid3d.h`, ct_step/abstract/ct_abstractstep.h, ct_global/ct_context.h, ct_log/ct_logmanager.h, pluginentryinterface.h (from stl_pluginentry.h), and loginterface.h (from step/stl_stepcreategrid3d.cpp).
* _Description_: This is the primary and most significant dependency. Your plugin is designed to extend this framework, relying on its core classes, data structures, and plugin architecture.

2. **Qt Framework**:

* _Evidence_: Usage of QString, Q_OBJECT, Q_PLUGIN_METADATA, Q_INTERFACES, QList, qDebug(), tr(), QtConcurrent, etc.
* _Description_: Qt is a cross-platform application framework widely used for GUI development, but also for its core utilities like string manipulation, collections, and in this case, the plugin system (Q_EXPORT_PLUGIN2 or Q_PLUGIN_METADATA).

3. **Eigen Library:**

* _Evidence_: Usage of Eigen::Vector3d, Eigen::MatrixXd (implicitly, as seen in type aliases like Vec3d in stl_stepcreategrid3d.cpp and directly in stl_openactivecontours.hpp).
* _Description_: Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.

4. **OpenCV Library:**

* _Evidence_: The include #include "opencv2/core/mat.hpp" in stl_grid3d.hpp.
* _Description_: OpenCV (Open Source Computer Vision Library) is an extensive library for computer vision and machine learning tasks. Here, at least its core module (for cv::Mat-like structures, though it's not directly used in the provided snippet of stl_grid3d.hpp but its inclusion suggests potential use or past use) is being included.

5. **OpenMP (Compiler Support):**

* Evidence: #include <omp.h> in step/stl_stepcreategrid3d.cpp.
* Description: OpenMP is an API for shared-memory parallel programming. This isn't a library you typically "install" separately in the same way as Qt or OpenCV, but rather a feature that needs to be supported and enabled by your C++ compiler (e.g., via compiler flags like -fopenmp for GCC/Clang).

In summary, to build this plugin, a development environment would need:

A C++ compiler (with OpenMP support).
The Computree SDK/development files.
The Qt development libraries.
The Eigen library headers.
The OpenCV development libraries (at least the core module).
The C++ Standard Library (providing <vector>, <thread>, <future>, etc.) is assumed to be part of any standard C++ development setup.

## Execution Flow Explanation

**Step Execution (Example: STL_STEPCreateGrid3D):**

When the user or the framework decides to execute a specific step (e.g., STL_STEPCreateGrid3D):
* createNewInstance(): A new instance of the step is created.
* declareInputModels(): The step declares its required inputs.
* declareOutputModels(): The step declares its expected outputs.
* fillPostInputConfigurationDialog(): If the step has parameters, this method populates a configuration dialog.
* compute(): This is the core method where the actual processing logic resides.

STL_STEPCreateGrid3D::compute(): This is the core method where the actual processing logic resides.

This is a detailed breakdown of the `compute()` method for the `STL_STEPCreateGrid3D` step:

*   **Loop through Input Groups:** The method iterates over `CT_StandardItemGroup` instances provided as input.
*   **Get Inputs:** Retrieves the `PointCloud` and `NormalCloud` from the current group.
*   **Calculate Bounding Box:** Calls `inPointCloud->boundingBox()` (a method of `CT_AbstractItemDrawableWithPointCloud`, part of the Computree framework) to determine the spatial extent of the input.
*   **Setup Multithreading:** Prepares for parallel processing using `std::async`.
*   **Launch Async Tasks (Loop):** For subsets of the input points, asynchronous tasks are launched.
    *   **Inside each `std::async` lambda (executed in a separate thread):**
        *   `STL_Grid3D<DataT>::createGrid3DFromXYZCoords()`: Creates a grid to store "vote" counts and another for ray lengths.
        *   `new STL_Grid3DBeamVisitor(votes_grid)`: A `STL_Grid3DBeamVisitor` is created to modify the vote grid.
        *   `new STL_Grid3DWooTraversalAlgorithm(...)`: An instance of `STL_Grid3DWooTraversalAlgorithm` is set up for ray tracing.
        *   **Loop through points in the subset:**
            *   `STL_Grid3DWooTraversalAlgorithm::compute()`: Traces rays.
                *   `STL_Grid3DBeamVisitor::visit()`: Increments cell values in the vote grid (`votes_grid->addValueAtIndex()`, a method from `STL_Grid3D` or its base `CT_Grid3D`).
                *   The `ray_length_grid` is also updated (`ray_length_grid->addValueAtIndex()`).
        *   **Return Result:** The thread returns the generated `votes_grid` and `ray_length_grid`.
*   **Collect Results:** The main thread waits for all `std::future` tasks to complete.
*   **Merge Grids:**
    *   The `votes_grid` instances are merged using `STL_Grid3D<DataT>::operator+=()`.
    *   The `ray_length_grid` instances are merged similarly.
*   **Finalize Grid Properties:**
    *   `STL_Grid3D<DataT>::setPointCloudPtr()`: Associates input data.
    *   `STL_Grid3D<DataT>::setGridRayLength()`: Attaches the ray length grid.
    *   `STL_Grid3D<DataT>::setRealRayValueDivadedByVisit()`: Normalizes ray lengths.
    *   `grid_3d->computeMinMax()`: Calculates min/max values (method from `STL_Grid3D` or its base `CT_Grid3D`).
*   **Add Outputs:** The resulting grids are added as output items.
*   **End Group Loop:** Continues to the next input group if any.

This graph depicts the primary execution flow starting from `ST_STL_PluginEntry`, focusing on the plugin's initialization and the execution of a specific processing step, using `STL_STEPCreateGrid3D` as a representative example.

### 1. Plugin Loading and Initialization

*   **Application Starts & Loads Plugins:** The main application (likely a framework like Computree) initiates the plugin loading process.
*   **Instantiate `ST_STL_PluginEntry`:**
    *   The constructor `ST_STL_PluginEntry::ST_STL_PluginEntry()` is called.
    *   Inside the constructor, a new `ST_STL_StepPluginManager` is created and stored in `_stepPluginManager`.
*   **Framework Calls `ST_STL_PluginEntry::getPlugin()`:** The framework requests the core plugin logic.
    *   This method returns the previously created `_stepPluginManager` instance.

### 2. Step Registration

*   **Framework Calls `_stepPluginManager->loadGenericsStep()`:** The framework invokes this method on the `ST_STL_StepPluginManager` to discover the generic processing steps provided by the plugin.
    *   Inside `loadGenericsStep()`:
        *   `_stepPluginManager.addNewPointsStep<STL_STEPCreateGrid3D>()` is called to register the `STL_STEPCreateGrid3D` step.
        *   Similarly, `addNewPointsStep<STL_StepFilterGrid3D>()` and other `addNewPointsStep<...>()` calls register other available processing steps (e.g., `STL_StepFilterGrid3DByValue`, `STL_StepFilterByRatio`, `STL_StepExtractCurvesFromGrid3D`).

### 3. Step Execution Lifecycle (Example: `STL_STEPCreateGrid3D`)

When a user or the framework selects a specific step (e.g., "STL: 1 - Créer une grille 3D à partir d'un nuage de points", which corresponds to `STL_STEPCreateGrid3D`) for execution, the following lifecycle methods are typically invoked by the framework:

*   **`STL_STEPCreateGrid3D::createNewInstance()`:** The framework calls this to get a new object of the step. A `new STL_STEPCreateGrid3D()` is returned.
*   **`STL_STEPCreateGrid3D::declareInputModels()`:** The step informs the framework about the input data it expects.
*   **`STL_STEPCreateGrid3D::declareOutputModels()`:** The step informs the framework about the output data it will produce.
*   **`STL_STEPCreateGrid3D::fillPostInputConfigurationDialog()`:** If the step has user-configurable parameters (like "Spatial resolution"), this method is called to populate a dialog for user input.
*   **`STL_STEPCreateGrid3D::compute()`:** This is the core method where the actual data processing logic for the step resides.

### 4. Inside `STL_STEPCreateGrid3D::compute()`

This is a detailed breakdown of the `compute` method for the `STL_STEPCreateGrid3D` step:

*   **Loop through Input Groups:** The method iterates over `CT_StandardItemGroup` instances provided as input.
*   **Get Inputs:** Retrieves the `PointCloud` and `NormalCloud` from the current group.
*   **Calculate Bounding Box:** Calls `inPointCloud->boundingBox()` to determine the spatial extent of the input.
*   **Setup Multithreading:** Prepares for parallel processing using `std::async`.
*   **Launch Async Tasks (Loop):** For subsets of the input points, asynchronous tasks are launched.
    *   **Inside each `std::async` lambda (executed in a separate thread):**
        *   `STL_Grid3D<int>::createGrid3DFromXYZCoords()`: Creates a grid to store "vote" counts.
        *   `STL_Grid3D<float>::createGrid3DFromXYZCoords()`: Creates a grid to store ray lengths.
        *   `new STL_Grid3DBeamVisitor(votes_grid)`: A visitor is created to modify the vote grid during ray traversal.
        *   `new STL_Grid3DWooTraversalAlgorithm(...)`: An instance of Woo's traversal algorithm is set up for ray tracing.
        *   **Loop through points in the subset:**
            *   `woo.compute(beam_forward, ..., ray_length_grid)`: Traces a ray in the forward normal direction.
                *   `visitor->visit()` (which calls `STL_Grid3DBeamVisitor::visit`): Increments the cell value in the `votes_grid` (`votes_grid->addValueAtIndex()`).
                *   The `ray_length_grid` is also updated directly within `woo.compute()` with the length of the ray segment in each traversed cell.
            *   `woo.compute(beam_backward, ..., ray_length_grid)`: Traces a ray in the backward normal direction, with similar visitor calls and grid updates.
        *   **Return Result:** The thread returns the generated `votes_grid` and `ray_length_grid`.
*   **Collect Results:** The main thread waits for all `std::future` tasks to complete using `future.get()` and collects the `Result` structs.
*   **Merge Grids:**
    *   The `votes_grid` instances from all threads are merged into a single `grid_3d` (using `*grid_3d += *grid_from_thread`).
    *   The `ray_length_grid` instances are merged into a single `grid_ray`.
*   **Finalize Grid Properties:**
    *   `grid_3d->setPointCloudPtr()`: Associates the input point cloud and normals with the grid.
    *   `grid_3d->setGridRayLength(grid_ray)`: Attaches the merged ray length grid.
    *   `grid_3d->setRealRayValueDivadedByVisit()`: Normalizes ray length values by the number of votes/visits.
    *   `grid_3d->computeMinMax()`: Calculates the minimum and maximum data values in the grid.
*   **Add Outputs:**
    *   `group->addSingularItem(_outSTLGrid3D, grid_3d)`: Adds the final vote grid to the output.
    *   `group->addSingularItem(_outSTLGridRayLength, grid_ray)`: Adds the final ray length grid to the output.
*   **End Group Loop:** Continues to the next input group if any.

### 5. Plugin Unloading

*   **Application Closes / Unloads Plugin:** When the application is shutting down or the plugin is explicitly unloaded.
*   **`ST_STL_PluginEntry::~ST_STL_PluginEntry()`:** The destructor of the plugin entry point is called.
    *   `delete _stepPluginManager;`: This deallocates the `ST_STL_StepPluginManager`.
    *   This, in turn, calls `ST_STL_StepPluginManager::~ST_STL_StepPluginManager()`.

This flow illustrates how the plugin integrates with the framework, registers its capabilities, and executes complex data processing tasks, including parallel computation for performance.


## Fonctionnement général

```mermaid
  flowchart TD
    A[Application Starts] --> B(Load Plugins)

    B --> C[Instantiate ST_STL_PluginEntry]
    C --> C1[ST_STL_PluginEntry::ST_STL_PluginEntry]
    C1 --> C2[new ST_STL_StepPluginManager]

    B --> D[Framework calls ST_STL_PluginEntry::getPlugin]
    D --> F[Returns _stepPluginManager ST_STL_StepPluginManager instance]

    F --> G[Framework calls _stepPluginManager->loadGenericsStep]
    G --> H1["_stepPluginManager.addNewPointsStep&lt;STL_STEPCreateGrid3D&gt;()"]
    G --> H2["_stepPluginManager.addNewPointsStep&lt;STL_StepFilterGrid3D&gt;()"]
    G --> H3["... (registers other steps) ..."]

    I[User/Framework selects a step, e.g., STL_STEPCreateGrid3D] --> J{Step Execution Lifecycle}
    J --> K[Framework calls STL_STEPCreateGrid3D::createNewInstance]
    K --> K1[new STL_STEPCreateGrid3D]
    J --> L[Framework calls STL_STEPCreateGrid3D::declareInputModels]
    J --> M[Framework calls STL_STEPCreateGrid3D::declareOutputModels]
    J --> N[Framework calls STL_STEPCreateGrid3D::fillPostInputConfigurationDialog]
    J --> O[Framework calls STL_STEPCreateGrid3D::compute]
    P[Application Closes / Unloads Plugin] --> Q[ST_STL_PluginEntry::~ST_STL_PluginEntry]
    Q --> R[delete _stepPluginManager]
    R --> S[ST_STL_StepPluginManager::~ST_STL_StepPluginManager]
```
## Méthode Compute dans STL_STEPCreateGrid3D

```mermaid
flowchart TD
subgraph STL_STEPCreateGrid3D_compute [compute method for STL_STEPCreateGrid3D]
        
        O_Loop[For each CT_StandardItemGroup in input] --> O1
        O1[Get PointCloud & NormalCloud inputs] --> O2
        O2["inPointCloud->boundingBox()"] --> O3
        O3[Setup Multithreading with std::async] --> O4
        O4[Loop: Launch async tasks for point subsets] --> Task_Subgraph

        subgraph Task_Subgraph [Inside std::async lambda per thread]
            
            L1["STL_Grid3D&lt;int&gt;::createGrid3DFromXYZCoords() (votes grid)"] --> L2
            L2["STL_Grid3D&lt;float&gt;::createGrid3DFromXYZCoords() (ray length grid)"] --> L3
            L3["new STL_Grid3DBeamVisitor(votes_grid)"] --> L4
            L4["new STL_Grid3DWooTraversalAlgorithm(votes_grid, ..., visitorArr)"] --> L5
            L5[Loop through points in subset] --> L6
            L6["woo.compute(beam_forward, ..., ray_length_grid)"] --> L6_Visit
            L6_Visit["visitor->visit() (STL_Grid3DBeamVisitor::visit)"] --> L6_AddVote["votes_grid->addValueAtIndex()"]
            L6 --> L6_AddRay["ray_length_grid->addValueAtIndex()"]
            L5 --> L7["woo.compute(beam_backward, ..., ray_length_grid)"] --> L7_Visit
            L7_Visit["visitor->visit() (STL_Grid3DBeamVisitor::visit)"] --> L7_AddVote["votes_grid->addValueAtIndex()"]
            L7 --> L7_AddRay["ray_length_grid->addValueAtIndex()"]
            L5 --> L8_EndLoopPoints[End Point Loop]
            L8_EndLoopPoints --> L9[Return Result votes_grid, ray_length_grid]
        end

        O4 --> O5[Collect results from all futures future.get]
        O5 --> O6["Merge vote grids (*grid_3d += *grid_from_thread)"]
        O6 --> O7["Merge ray length grids (*grid_ray += *g_ray_from_thread)"]
        O7 --> O8["grid_3d->setPointCloudPtr()"]
        O8 --> O9["grid_3d->setGridRayLength(grid_ray)"]
        O9 --> O10["grid_3d->setRealRayValueDivadedByVisit()"]
        O10 --> O11["grid_3d->computeMinMax()"]
        O11 --> O12["group->addSingularItem(_outSTLGrid3D, grid_3d)"]
        O12 --> O13["group->addSingularItem(_outSTLGridRayLength, grid_ray)"]
        O13 --> O_EndLoopGroup[End Group Loop]
    end
```
# User-Configurable Processing Parameters

Okay, I've reviewed the `fillPostInputConfigurationDialog` methods for each of the processing steps in your plugin. Here's a breakdown of the parameters that users can set, presented in Markdown format:


1. **STL_STEPCreateGrid3D** (Créer une grille 3D à partir d'un nuage de points)

* Spatial resolution (_grid_resolution):
  * Type: Double
  * Description: 3d Grid: spatial resolution. Defines the size of each voxel in the grid.
  * Unit: [m]
  * Range: 0.0001 to 2.0
  * Decimals: 4
  * Default: 0.2

2. STL_StepFilterGrid3D (Filtre une grille 3D selon ses voisins)

* Nombre ligne et colonne de voisin à comparer à la cellule courante (_neighbours):
  * Type: Integer
  * Description: Specifies the size of the 2D neighborhood (in the X and Y dimensions of grid slices) around a cell to check if the current cell is a local maximum.
  * Range: 1 to 100
  * Default: 1

3. STL_StepFilterGrid3DByValue (Filtre une grille 3D selon un seuil fixe)

* Fixed threshold (_thresh):
  * Type: Integer
  * Description: Seuil fixe. Grid cells with values below this threshold will be filtered out (typically set to 0).
  * Range: 0 to std::numeric_limits<int>::max()
  * Default: 10

4. STL_StepFilterByRatio (Filtre une grille 3D - based on ray consistency)

* Ratio threshold (_ratio_thresh):
  * Type: Double
  * Description: Si le ratio calculé est inférieur à celui-ci toutes les valeurs du point sont supprimées, sinon les valeurs ayant eu le moins de votes cumulés sont supprimées. Voir la description de l'étape pour plus d'explication. (This refers to a ratio comparing votes from opposite ray directions).
  * Range: 0.0001 to 100.0
  * Decimals: 4
  * Default: 2.0

5. STL_StepExtractCurvesFromGrid3D (Créer des courbes caractéristiques dans une grille 3D)

* Nombre d'arbre recherché (_nSnakesMax):
  * Type: Integer
  * Description: Renseignez le nombre d'arbre qu'il existe dans la scène. (The number of characteristic curves/snakes the algorithm should attempt to find).
  * Range: 1 to 100000
  * Default: 1
* Hauteur maximum de l'arbre (_treeHeightMaximum):
  * Type: Double
  * Description: Maximum expected height of a tree/curve.
  * Unit: [m]
  * Range: 0 to 99999999
  * Decimals: 3
  * Default: 30.0
* Longueur minimum de la courbe (_longueurMin):
  * Type: Double
  * Description: Indiquez la longueur minimum d'une courbe. Si une courbe n'a pas la longueur requise elle n'apparaitra pas dans les résultats.
  * Range: 0 to 100
  * Decimals: 2
  * Default: 1.0
* Hauteur minimum des graines (_minHeightForMaximumSearch):
  * Type: Double
  * Description: Définissez la hauteur minimum à partir du sol où la recherche à le droit de débuter. (Minimum height above ground for initial seed point search).
  * Unit: [m]
  * Range: 1e-06 to 100
  * Decimals: 6
  * Default: 1.1
* Hauteur maximum des graines (_maxHeightForMaximumSearch):
  * Type: Double
  * Description: Définissez la hauteur maximum à partir du sol où la recherche à le droit de débuter. (Maximum height above ground for initial seed point search).
  * Unit: [m]
  * Range: 1e-06 to 100
  * Decimals: 6
  * Default: 2.0
* Advanced Mode Parameters (Mode avancée):
  * Energie des contours actifs:
    * Alpha (_alpha):
      * Type: Double
      * Description: Joue sur l'élasticité de la courbe. Plus "Alpha" est petit et plus la courbe est élastique. (Controls elasticity).
      * Range: 1e-06 to 100
      * Decimals: 6
      * Default: 1.5
    * Beta (_beta):
      * Type: Double
      * Description: Joue sur la flexion de la courbe. Si "Beta" est grand la courbe sera plus lisse et si il est petit il permet à la courbe de former des vagues. (Controls stiffness/bending).
      * Range: 1e-06 to 100
      * Decimals: 6
      * Default: 1.5
    * Gamma (_gama):
      * Type: Double
      * Description: Joue sur l'attraction des maxima. Plus "Gamma" est fort et plus la courbe est attirée par les forts maxima. (Controls attraction to image features/maxima).
      * Range: 1e-06 to 100
      * Decimals: 6
      * Default: 1.3
  * Initialisation de la recherche des maxima:
    * Nombre de points minimum d'un cercle (_minValueForGrid3DMaxima):
      * Type: Integer
Description: Indiquez le nombre de points minimum qu'un cercle doit avoir pour être considéré comme maxima par l'algorithme de recherche. (Minimum value a grid cell must have to be considered an initial maximum).
Range: 1 to 100000
Default: 10
Taille de fenêtre d'analyse des maxima locaux (_grid3DMaximaNeighbourhoodSize):
Type: Integer
Description: Lors de l'initialisation l'algorithme recherche tous les maxima locaux. Si deux maxima sont contenus dans la fenêtre d'analyse le plus grand des deux (ou si ils sont égaux : le premier trouvé) est gardé en mémoire. La valeur indiquée représente le nombre de cellules. Plus cette valeur est grande et plus les maxima seront rassemblés. (Neighborhood size for local maxima detection).
Range: 1 to 100000
Default: 1
Croissance des contours actifs:
Vitesse de croissance (_growCoeff):
Type: Double
Description: Choix entre vitesse et précision. Augmenter la valeur si vous souhaitez que le traitement aille plus vite cependant il sera moins précis. (Growth speed coefficient).
Range: 1e-06 to 100
Decimals: 6
Default: 1.0
Angle du cone de recherche (_angleConeRecherche):
Type: Double
Description: Angle of the search cone for growing the active contour.
Unit: [°]
Range: 5 to 80
Decimals: 4
Default: 20.0
Longueur du cone de recherche (_tailleConeRechercheCm):
Type: Double
Description: Length of the search cone.
Unit: [cm]
Range: 0.0001 to 99999
Decimals: 4
Default: 10.0
Seuil de fiabilité (_seuilSigmaL1):
Type: Double
Description: Représente la fiabilité de la croissance entre 0 et 1. Si le calcul de la fiabilité est inférieur à cette valeur l'algorithme arrête la croissance de la courbe courante. La fiabilité est par exemple réduite lors d'un départ de branchaison. (Reliability threshold for curve growth, 0 to 1).
Range: 0 to 1
Decimals: 4
Default: 0.75
Optimisation:
Nombre de pas d'optimisation maximum (_nIterMaxOptim):
Type: Integer
Description: Indiquez une valeur forte pour que l'algorithme est assez de temps pour optimiser la forme de la courbe. Evitez une valeur trop forte afin d'arrêtez l'optimisation dans un temps raisonable. (Maximum iterations for curve shape optimization).
Range: 0 to 99999999
Default: 1000
Vitesse d'optimisation (_timeStep):
Type: Double
Description: Choix entre vitesse et précision. Augmenter la valeur si vous souhaitez que le traitement aille plus vite cependant il sera moins précis. (Optimization speed/time step).
Range: 1e-06 to 100
Decimals: 6
Default: 0.001
Seuil de mouvement (_threshGradMove):
Type: Double
Description: Représente la différence entre deux optimisations de la courbe. Si cette différence est inférieur au seuil indiqué l'algorithme arrête l'optimisation de la courbe courante. (Movement threshold to stop optimization).
Range: 0.0000001 to 1
Decimals: 7
Default: 0.001
Recherche de fourches:
Active (_forkSearchActive):
Type: Boolean
Description: Active ou non la recherche de fourches. (Activates/deactivates fork search).
Default: false
Nombre de niveau de fourches par arbre (_nForkLevels):
Type: Integer
Description: Représente le nombre de niveau de fourches à rechercher par arbre. Un niveau plus élevé peut rendre le calcul incroyablement long dépendamment du nombre de fourches et des fourches potentielles à différents niveaux. (Number of fork levels to search per tree).
Range: 1 to 3
Default: 1
