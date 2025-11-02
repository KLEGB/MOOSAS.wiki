This is an auto-generated documentation for Ruby files by tongyi AI, including classes, global methods and their comments.  
The description may have confusion due to the poor interpretability of LLM. If you are confused please directly contact me.

## File Index
1. [MMR.rb](#mmr-rb)
2. [MoosasAnalysis.rb](#moosasanalysis-rb)
3. [MoosasConstant.rb](#moosasconstant-rb)
4. [MoosasDayligt.rb](#moosasdayligt-rb)
5. [MoosasEnergy.rb](#moosasenergy-rb)
6. [MoosasFoam.rb](#moosasfoam-rb)
7. [MoosasGA.rb](#moosasga-rb)
8. [MoosasGrid.rb](#moosasgrid-rb)
9. [MoosasLock.rb](#moosaslock-rb)
10. [MoosasMap.rb](#moosasmap-rb)
11. [MoosasMeta.rb](#moosasmeta-rb)
12. [MoosasModel.rb](#moosasmodel-rb)
13. [MoosasNanji.rb](#moosasnanji-rb)
14. [MoosasNSGA2.rb](#moosasnsga2-rb)
15. [MoosasOptimizer.rb](#moosasoptimizer-rb)
16. [MoosasPerformanceEvaluator.rb](#moosasperformanceevaluator-rb)
17. [MoosasRadiance.rb](#moosasradiance-rb)
18. [MoosasRender.rb](#moosasrender-rb)
19. [MoosasShapeGenerator.rb](#moosasshapegenerator-rb)
20. [MoosasSky.rb](#moosassky-rb)
21. [MoosasSolar.rb](#moosassolar-rb)
22. [MoosasStandard.rb](#moosasstandard-rb)
23. [MoosasSunhour.rb](#moosassunhour-rb)
24. [MoosasUI.rb](#moosasui-rb)
25. [MoosasUrban.rb](#moosasurban-rb)
26. [MoosasUtils.rb](#moosasutils-rb)
27. [MoosasVent.rb](#moosasvent-rb)
28. [MoosasWeather.rb](#moosasweather-rb)
29. [MoosasWebDialog.rb](#moosaswebdialog-rb)
30. [MPath.rb](#mpath-rb)

---

## <a id="mmr-rb"></a>MMR.rb

### Global Methods Index
| Method | Link |
|--------|------|
| `self.recognize_floor` | [View Details](#mmr-rb-global-self-recognize_floor) |
| `self.all_recognized_faces` | [View Details](#mmr-rb-global-self-all_recognized_faces) |
| `self.attach_shading` | [View Details](#mmr-rb-global-self-attach_shading) |
| `self.update_model` | [View Details](#mmr-rb-global-self-update_model) |
| `self.is_glazing` | [View Details](#mmr-rb-global-self-is_glazing) |
| `self.get_category` | [View Details](#mmr-rb-global-self-get_category) |
| `self.model_to_text` | [View Details](#mmr-rb-global-self-model_to_text) |
| `self.geo_to_lib` | [View Details](#mmr-rb-global-self-geo_to_lib) |
| `self.exec_transform` | [View Details](#mmr-rb-global-self-exec_transform) |
| `self.read_xml` | [View Details](#mmr-rb-global-self-read_xml) |
| `self.find_geometry` | [View Details](#mmr-rb-global-self-find_geometry) |
| `self.construct_by_boundary` | [View Details](#mmr-rb-global-self-construct_by_boundary) |
| `self.construct_face` | [View Details](#mmr-rb-global-self-construct_face) |
| `self.construct_space` | [View Details](#mmr-rb-global-self-construct_space) |
| `self.generate_plane_id` | [View Details](#mmr-rb-global-self-generate_plane_id) |
| `self.traverse_faces` | [View Details](#mmr-rb-global-self-traverse_faces) |
| `self.get_world_transformation` | [View Details](#mmr-rb-global-self-get_world_transformation) |
| `self.show_space_info` | [View Details](#mmr-rb-global-self-show_space_info) |
| `self.select_space_walls` | [View Details](#mmr-rb-global-self-select_space_walls) |
| `self.show_all_face` | [View Details](#mmr-rb-global-self-show_all_face) |
| `self.hide_all_face` | [View Details](#mmr-rb-global-self-hide_all_face) |
| `self.visualize_factor` | [View Details](#mmr-rb-global-self-visualize_factor) |
| `self.simplified` | [View Details](#mmr-rb-global-self-simplified) |
| `self.draw_coplanar_face` | [View Details](#mmr-rb-global-self-draw_coplanar_face) |
| `self.add_2d_face` | [View Details](#mmr-rb-global-self-add_2d_face) |

---

### Global Methods Details

#### <a id="mmr-rb-global-self-recognize_floor"></a>`self.recognize_floor`
- **Type:** Class Method
- **Parameters:** remodel
- **Comments:**
  > Recognizes floors and constructs spaces from the SketchUp model.
  > Function:
  > Exports model geometry, runs transformation processing, identifies spaces (including ground floor),
  > assigns face types, attaches shading, and updates the model with recognized elements.
  > Parameters:
  > remodel (bool, optional): Whether to remodel the model (solve duplicates/redundancies). Defaults to false.
  > Returns:
  > MoosasModel: The constructed model containing recognized spaces, faces, and shading elements.

---

#### <a id="mmr-rb-global-self-all_recognized_faces"></a>`self.all_recognized_faces`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Retrieves all non-deleted recognized faces.
  > Function:
  > Filters the stored recognized faces to exclude those that have been deleted from the model.
  > Parameters:
  > None
  > Returns:
  > Array[MoosasFace]: List of non-deleted MoosasFace objects.

---

#### <a id="mmr-rb-global-self-attach_shading"></a>`self.attach_shading`
- **Type:** Class Method
- **Parameters:** model, shdingface
- **Comments:**
  > Attaches shading properties to a face and adds it to the model's shading list.
  > Function:
  > Sets the face type to surrounding shading, adds it to the model's shading collection,
  > and assigns the appropriate material.
  > Parameters:
  > model (MoosasModel): The model to which the shading face is added.
  > shdingface (MoosasFace): The face to be marked as shading.
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-update_model"></a>`self.update_model`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Updates the model if changes in recognized faces are detected.
  > Function:
  > Checks if the current model exists and if the number of recognized faces has changed;
  > triggers re-recognition (remodel) if updates are needed.
  > Parameters:
  > None
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-is_glazing"></a>`self.is_glazing`
- **Type:** Class Method
- **Parameters:** face
- **Comments:**
  > Determines if a face is glazing based on material transparency.
  > Function:
  > Checks if the face has a material with alpha value below the threshold (semi-transparent).
  > Parameters:
  > face (Sketchup::Face): The face to check.
  > Returns:
  > bool: True if the face is glazing, False otherwise.

---

#### <a id="mmr-rb-global-self-get_category"></a>`self.get_category`
- **Type:** Class Method
- **Parameters:** face
- **Comments:**
  > Retrieves the category code of a face.
  > Function:
  > Maps the face's defined material type (or glazing status) to a standardized category code.
  > Parameters:
  > face (Sketchup::Face): The face to categorize.
  > Returns:
  > Integer: Category code (e.g., 3 for wall, 5 for glazing, 0 for default).

---

#### <a id="mmr-rb-global-self-model_to_text"></a>`self.model_to_text`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Exports model geometry to text-based .geo files.
  > Function:
  > Traverses selected faces/groups, applies world transformations, converts coordinates to meters,
  > and writes face data (vertices, normals, categories) to .geo files.
  > Parameters:
  > None
  > Returns:
  > Hash: Contains geometries (MoosasFace list), input_file (geo paths), output_file (xml paths),
  > geo_file (processed geo paths), and owl_file (ontology paths).

---

#### <a id="mmr-rb-global-self-geo_to_lib"></a>`self.geo_to_lib`
- **Type:** Class Method
- **Parameters:** geo_file, reform
- **Comments:**
  > Imports processed .geo files and reconstructs faces in the SketchUp model.
  > Function:
  > Reads .geo data, projects vertices to coplanar positions, creates faces with materials,
  > and updates the geometries list with new MoosasFace objects.
  > Parameters:
  > geo_file (Array[String]): Paths to processed .geo files.
  > reform (bool, optional): Whether to reconstruct faces. Defaults to true.
  > Returns:
  > Array[MoosasFace]: Updated list of reconstructed MoosasFace objects.

---

#### <a id="mmr-rb-global-self-exec_transform"></a>`self.exec_transform`
- **Type:** Class Method
- **Parameters:** input_file, output_file, geo_file, remodel
- **Comments:**
  > Executes Python transformation script to process .geo files.
  > Function:
  > Generates Python code to run MoosasPy.transform, handles model processing (duplicate removal, etc.),
  > and executes the script with appropriate Python interpreter.
  > Parameters:
  > input_file (Array[String]): Paths to input .geo files.
  > output_file (Array[String]): Paths to output .xml files.
  > geo_file (Array[String]): Paths to processed .geo files.
  > remodel (bool, optional): Whether to enable advanced processing. Defaults to false.
  > Returns:
  > bool: True if the Python script executed successfully, False otherwise.

---

#### <a id="mmr-rb-global-self-read_xml"></a>`self.read_xml`
- **Type:** Class Method
- **Parameters:** files
- **Comments:**
  > Reads .xml files and constructs space objects from processed geometry data.
  > Function:
  > Parses wall, face, glazing, and space data from .xml, constructs MoosasEdge and MoosasSpace objects,
  > and maps geometry to spaces.
  > Parameters:
  > files (Array[String]): Paths to .xml files containing space data.
  > Returns:
  > Array[MoosasSpace]: List of constructed space objects, or nil if files are missing.

---

#### <a id="mmr-rb-global-self-find_geometry"></a>`self.find_geometry`
- **Type:** Class Method
- **Parameters:** idd
- **Comments:**
  > Finds a MoosasFace by its ID.
  > Function:
  > Searches the stored geometries list to find a MoosasFace matching the given ID.
  > Parameters:
  > idd (String/Integer): ID of the MoosasFace to find.
  > Returns:
  > MoosasFace or nil: The matching MoosasFace if found, nil otherwise.

---

#### <a id="mmr-rb-global-self-construct_by_boundary"></a>`self.construct_by_boundary`
- **Type:** Class Method
- **Parameters:** _element, entities, offset_height
- **Comments:**
  > Constructs a face from boundary points in the model.
  > Function:
  > Reads boundary points from an XML element, adjusts z-coordinate with offset, creates a face in a group,
  > and returns a MoosasFace with world transformation.
  > Parameters:
  > _element (REXML::Element): XML element containing boundary points.
  > entities (Sketchup::Entities): Entities container to create the face in.
  > offset_height (Float, optional): Z-axis offset for the face. Defaults to 0.
  > Returns:
  > MoosasFace: The constructed face with calculated height and transformation.

---

#### <a id="mmr-rb-global-self-construct_face"></a>`self.construct_face`
- **Type:** Class Method
- **Parameters:** _element, glazings
- **Comments:**
  > Constructs a MoosasFace from XML element data and glazing mappings.
  > Function:
  > Retrieves face IDs, glazing IDs, and height from XML, finds corresponding geometries,
  > attaches glazing data to the face, and returns the face list.
  > Parameters:
  > _element (REXML::Element): XML element containing face data.
  > glazings (Hash): Hash mapping glazing UIDs to their XML elements.
  > Returns:
  > Array[MoosasFace] or nil: List of constructed MoosasFace objects, nil if face is not found.

---

#### <a id="mmr-rb-global-self-construct_space"></a>`self.construct_space`
- **Type:** Class Method
- **Parameters:** _element, _floor, _ceil, _bound
- **Comments:**
  > Constructs a MoosasSpace from floor, ceiling, boundary, and XML data.
  > Function:
  > Initializes a space with floor/ceiling faces, boundary edges, height, and ID;
  > marks space as outer/inner based on boundary walls.
  > Parameters:
  > _element (REXML::Element): XML element containing space metadata (height, ID, etc.).
  > _floor (Array[MoosasFace]): List of floor faces for the space.
  > _ceil (Array[MoosasFace]): List of ceiling faces for the space.
  > _bound (Array[MoosasEdge]): List of boundary edges for the space.
  > Returns:
  > MoosasSpace or nil: The constructed space object, nil if required components are missing.

---

#### <a id="mmr-rb-global-self-generate_plane_id"></a>`self.generate_plane_id`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Generates a unique ID for a plane/face.
  > Function:
  > Creates a random 8-character alphanumeric code prefixed with p_0x for unique identification.
  > Parameters:
  > None
  > Returns:
  > String: Unique plane ID (e.g., p_0xa3f2d4e5).

---

#### <a id="mmr-rb-global-self-traverse_faces"></a>`self.traverse_faces`
- **Type:** Class Method
- **Parameters:** entity, path, &func
- **Comments:**
  > Recursively traverses entities to find all faces.
  > Function:
  > Iterates through groups, components, entities collections, and selections to find faces;
  > executes a callback function with each face and its parent path.
  > Parameters:
  > entity (Sketchup::Entity/Enumerable): Entity to traverse (face, group, entities, etc.).
  > path (Array[Sketchup::Group/ComponentInstance], optional): Parent path of the current entity. Defaults to empty array.
  > &func (Proc): Callback function to execute for each face (accepts 1 or 2 arguments: face, path).
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-get_world_transformation"></a>`self.get_world_transformation`
- **Type:** Class Method
- **Parameters:** entity
- **Comments:**
  > Calculates the world transformation matrix for an entity.
  > Function:
  > Traverses the entity's parent hierarchy (groups/components), collects transformation matrices,
  > and computes the total transformation from local to world coordinates.
  > Parameters:
  > entity (Sketchup::Entity): The entity to compute the transformation for (face, edge, etc.).
  > Returns:
  > Geom::Transformation: Total transformation matrix from local to world coordinates.

---

#### <a id="mmr-rb-global-self-show_space_info"></a>`self.show_space_info`
- **Type:** Class Method
- **Parameters:** space
- **Comments:**
  > Adds text labels to the model showing space and face details.
  > Function:
  > Creates text entities at face centroids displaying space ID, face ID, area, material, WWR, and radiation data.
  > Parameters:
  > space (MoosasSpace): The space to display information for.
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-select_space_walls"></a>`self.select_space_walls`
- **Type:** Class Method
- **Parameters:** i
- **Comments:**
  > Highlights walls of a specific space by hiding other faces.
  > Function:
  > Hides all faces except those belonging to the specified space, and deletes existing text labels.
  > Parameters:
  > i (Integer): Index of the target space in the @spaces list.
  > Returns:
  > String: ID of the selected space.

---

#### <a id="mmr-rb-global-self-show_all_face"></a>`self.show_all_face`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Shows all hidden faces in the model.
  > Function:
  > Traverses all model entities, unhides all faces, and deletes existing text labels.
  > Parameters:
  > None
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-hide_all_face"></a>`self.hide_all_face`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Hides all faces in the model.
  > Function:
  > Traverses all model entities and hides all faces.
  > Parameters:
  > None
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-visualize_factor"></a>`self.visualize_factor`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Visualizes factor data for space boundaries.
  > Function:
  > Creates a group and adds visualization elements for boundary factors (e.g., radiation) of all spaces.
  > Parameters:
  > None
  > Returns:
  > None

---

#### <a id="mmr-rb-global-self-simplified"></a>`self.simplified`
- **Type:** Class Method
- **Parameters:** pts, offset
- **Comments:**
  > Simplifies a list of vertices by removing duplicate points.
  > Function:
  > Applies a z-axis offset, removes vertices that form zero-length edges, and converts vectors back to arrays.
  > Parameters:
  > pts (Array[Array[Float]]): List of vertices (x, y, z) to simplify.
  > offset (Float): Z-axis offset to apply to all vertices.
  > Returns:
  > Array[Array[Float]]: Simplified list of vertices.

---

#### <a id="mmr-rb-global-self-draw_coplanar_face"></a>`self.draw_coplanar_face`
- **Type:** Class Method
- **Parameters:** entities, pts, normal
- **Comments:**
  > Draws a coplanar face by projecting vertices to a target plane (corrects minor errors).
  > Function:
  > Normalizes the input normal, calculates the target plane equation, projects all vertices to the plane,
  > creates a face, and ensures the face normal matches the input.
  > Parameters:
  > entities (Sketchup::Entities): Entities container to create the face in.
  > pts (Array[Geom::Point3d/Array[Float]]): List of vertices (may have coplanarity errors).
  > normal (Geom::Vector3d/Array[Float]): Target normal vector for the coplanar face.
  > Returns:
  > Sketchup::Face or nil: The created coplanar face, nil if input is invalid.

---

#### <a id="mmr-rb-global-self-add_2d_face"></a>`self.add_2d_face`
- **Type:** Class Method
- **Parameters:** entities, pts, normal
- **Comments:**
  > Creates a 2D face by rotating vertices to align with a target normal.
  > Function:
  > Calculates center and axes from vertices and normal, rotates vertices to 2D (z=0), creates a face,
  > applies inverse rotation, and explodes the temporary group to get the final face.
  > Parameters:
  > entities (Sketchup::Entities): Entities container to create the face in.
  > pts (Array[Array[Float]]): List of 3D vertices to convert to 2D.
  > normal (Geom::Vector3d/Array[Float]): Target normal vector for the 2D face.
  > Returns:
  > Sketchup::Face or nil: The created 2D-aligned face, nil if creation fails.

---


---

## <a id="moosasanalysis-rb"></a>MoosasAnalysis.rb

### Global Methods Index
| Method | Link |
|--------|------|
| `self.main_analysis` | [View Details](#moosasanalysis-rb-global-self-main_analysis) |
| `self.params_analysis` | [View Details](#moosasanalysis-rb-global-self-params_analysis) |
| `self.multi_goal_params_analysis` | [View Details](#moosasanalysis-rb-global-self-multi_goal_params_analysis) |
| `self.params_analysis_mode_1` | [View Details](#moosasanalysis-rb-global-self-params_analysis_mode_1) |
| `self.params_analysis_mode_2` | [View Details](#moosasanalysis-rb-global-self-params_analysis_mode_2) |
| `self.get_target_bounds_info` | [View Details](#moosasanalysis-rb-global-self-get_target_bounds_info) |
| `self.update_moosas_model_parameters_setting` | [View Details](#moosasanalysis-rb-global-self-update_moosas_model_parameters_setting) |

---

### Global Methods Details

#### <a id="moosasanalysis-rb-global-self-main_analysis"></a>`self.main_analysis`
- **Type:** Class Method
- **Parameters:** require_recognize_model, building_type, require_radiation
- **Comments:**
  > """
  > Function
  > Perform main analysis including model recognition, energy analysis, and daylight factor calculation,
  > then store and send the results through web interface.
  > Parameters
  > require_recognize_model : str
  > A string indicating whether to perform model recognition. Expected values are "true" or "false".
  > If "true", the method will invoke model recognition; otherwise, it uses the current model.
  > building_type : str
  > The type of building for energy analysis. This affects how energy consumption is calculated.
  > require_radiation : str
  > A string indicating whether solar radiation analysis is required. Interpreted as boolean:
  > if "true", radiation will be included in energy analysis.
  > Returns
  > None
  > This method does not return a value. It sends analysis results via MoosasWebDialog,
  > updates metadata storage, and saves backup files.
  > """

---

#### <a id="moosasanalysis-rb-global-self-params_analysis"></a>`self.params_analysis`
- **Type:** Class Method
- **Parameters:** type, params
- **Comments:**
  > Function:
  > Perform parameter analysis for a given type and set of parameters in the current model context. The method handles different types of analyses (e.g., wall_u, win_u, etc.) using a specific mode, retrieves associated boundary information, and sends results to a web dialog if available. It also ensures model state is preserved via backup and restore operations.
  > Parameters:
  > type : str
  > A string specifying the type of parameter analysis to perform. Supported values include "wall_u", "win_u", "win_shgc", and "wwr". Other values are currently unhandled.
  > params : dict or list
  > Input parameters required for the analysis. Structure and content depend on the analysis type. Used as input for the corresponding analysis mode method.
  > Returns:
  > None
  > This method does not explicitly return a value. However, it modifies internal state (e.g., caches bounds data), generates analysis results stored in `results`, enriches them with boundary information, and optionally sends the results to a web-based dialog interface. Any exceptions during execution are logged.

---

#### <a id="moosasanalysis-rb-global-self-multi_goal_params_analysis"></a>`self.multi_goal_params_analysis`
- **Type:** Class Method
- **Parameters:** type, params
- **Comments:**
  > Function:
  > Perform multi-goal parameter analysis for specific building envelope components based on given parameters and analysis type.
  > The method supports different directional surfaces (e.g., south, east, west, north, roof) and modifies model parameters accordingly.
  > It conducts the analysis by backing up the current model state, executing the specified analysis mode, and restoring the model afterward.
  > Results include boundary information for each target and can be sent to a web dialog interface if available.
  > Parameters:
  > type : str
  > The type of analysis to perform. Currently supports "wwr" (window-to-wall ratio) and potentially other custom types.
  > Determines which analysis mode is invoked.
  > params : Array<Hash>
  > An array of hashes, each defining a parameter set for analysis. Each hash contains:
  > - "target": Integer indicating the building surface to modify:
  > 8 = all surfaces,
  > 0 = south wall,
  > 3 = east wall,
  > 1 = west wall,
  > 2 = north wall,
  > 4 = roof.
  > - "range": Array of two numeric values [min, max] specifying the parameter variation range.
  > - "step": Numeric value indicating the increment step within the range.
  > Returns:
  > None
  > This method does not return a value directly. Instead, it processes results internally and sends them asynchronously
  > via MoosasWebDialog.send() if a dialog instance is active. The actual results are structured as an array of hashes
  > containing analysis outcomes, including modified parameter values, associated boundary information ("bis"),
  > and potentially current performance metrics (e.g., energy).

---

#### <a id="moosasanalysis-rb-global-self-params_analysis_mode_1"></a>`self.params_analysis_mode_1`
- **Type:** Class Method
- **Parameters:** model, type, params
- **Comments:**
  > """
  > Function
  > Perform a parametric analysis on a building energy model by varying specific parameters
  > (such as window-to-wall ratio, U-values, SHGC) across a defined range and recording energy performance.
  > This method modifies the specified parameter for selected building boundaries (based on orientation),
  > runs energy simulations iteratively, and collects the resulting energy data. It supports different
  > types of envelope parameter analyses including WWR, wall U-value, window U-value, and window SHGC.
  > Parameters
  > model : object
  > The building energy model object that contains geometry, boundary conditions, and simulation settings.
  > Must support `get_all_bounds` and be compatible with `MoosasEnergy.analysis`.
  > type : str
  > The type of parameter to analyze. Supported values are:
  > - "wwr": Window-to-Wall Ratio
  > - "wall_u": Wall thermal transmittance (U-value)
  > - "win_u": Window U-value
  > - "win_shgc": Window Solar Heat Gain Coefficient
  > params : list of dict
  > A list of parameter configurations, each containing:
  > - "target" (int): Orientation target (e.g., MoosasConstant::ORIENTATION_ALL for all orientations).
  > - "range" (array-like): A two-element array specifying the [min, max] value range for the parameter.
  > - "step" (float): Increment step size for sweeping through the range.
  > - "name" (str): Descriptive name for this parameter set.
  > - "buildingtype" (str): Building type used in energy simulation (passed to MoosasEnergy.analysis).
  > Returns
  > list of dict
  > A list where each element represents the result of one parametric run, containing:
  > - "type" (str): The analyzed parameter type.
  > - "target" (int): The orientation target.
  > - "range" (list): The [min_v, max_v] range used.
  > - "step" (float): Step size used in the sweep.
  > - "values" (list of dict): List of {"x": param_value, "y": energy_result} pairs from simulation.
  > - "name" (str): Name identifier for the parameter set.
  > """

---

#### <a id="moosasanalysis-rb-global-self-params_analysis_mode_2"></a>`self.params_analysis_mode_2`
- **Type:** Class Method
- **Parameters:** model, type, params
- **Comments:**
  > Function:
  > Performs a parametric analysis on a building model using a specified parameter set, modifying
  > geometric or performance-related properties (e.g., window-to-wall ratio) and evaluating energy
  > consumption and daylighting performance across a range of values. This method supports multi-goal
  > evaluation by recording both energy usage and average daylight factor.
  > Parameters:
  > model : OpenStudio::Model::Model
  > The OpenStudio building model to be analyzed.
  > type : str
  > The type of parameter to vary; currently supports "wwr" (window-to-wall ratio). Other types
  > result in no parameter modification.
  > params : list of dict
  > A list of dictionaries, each defining a parameter variation scenario. Each dictionary contains:
  > - "target": int, specifies the orientation to modify (using MoosasConstant::ORIENTATION_ALL for all).
  > - "range": list of float, defines the [min, max] range of the parameter value.
  > - "step": float, increment step size for sweeping through the range.
  > - "buildingtype": str, building type used in energy simulation.
  > - "name": str, name identifier for the parameter set.
  > Returns:
  > list of dict
  > A list where each element is a dictionary containing:
  > - "type": str, the parameter type being varied.
  > - "target": int, the orientation target.
  > - "range": list of float, the [min, max] range of variation.
  > - "step": float, step size used.
  > - "values": list of dict, time-series data for each step with keys:
  > - "x": float, current parameter value.
  > - "y1": float, total energy consumption (summed over all fuel types).
  > - "y2": float, average daylight factor across the model.
  > - "name": str, name of the parameter set.

---

#### <a id="moosasanalysis-rb-global-self-get_target_bounds_info"></a>`self.get_target_bounds_info`
- **Type:** Class Method
- **Parameters:** type, target
- **Comments:**
  > """
  > Function
  > Get target bounds information based on the specified type and target.
  > This method retrieves a list of specific property values (such as WWR, U-values, or SHGC)
  > from boundary objects associated with a given target. The property extracted is determined
  > by the `type` parameter, which selects which attribute or setting from each bound to return.
  > Parameters
  > type : str
  > A string specifying the type of information to retrieve. Valid options include:
  > - "wwr": Window-to-wall ratio.
  > - "wall_u": U-value of the opaque wall component.
  > - "win_u": U-value of the glazing component.
  > - "win_shgc": Solar heat gain coefficient of the glazing component.
  > target : str
  > A string identifying the target whose bounds are to be queried. This key is used
  > to access the corresponding bounds stored in the class variable `@all_bounds_in_dir`.
  > Returns
  > list
  > A list of values corresponding to the requested property (`type`) for each bound
  > associated with the given `target`. The elements in the list are typically numeric
  > (Float), but may vary depending on the data stored in the bound objects' settings.
  > """

---

#### <a id="moosasanalysis-rb-global-self-update_moosas_model_parameters_setting"></a>`self.update_moosas_model_parameters_setting`
- **Type:** Class Method
- **Parameters:** tag, value
- **Comments:**
  > Function:
  > Updates the model parameters for a specific boundary type and target orientation in the Moosas model. The method modifies properties such as window-to-wall ratio (WWR), wall U-value, window U-value, and SHGC based on the provided tag and value.
  > Parameters:
  > tag : str
  > A string in the format "type-target", where "type" specifies the parameter to update
  > (e.g., "wwr", "wall_u", "win_u", "win_shgc"), and "target" indicates the orientation
  > index or MoosasConstant::ORIENTATION_ALL for all orientations.
  > value : float or str
  > The numeric value to set for the specified parameter. Will be converted to float before assignment.
  > Returns:
  > None
  > This method does not return a value. It performs in-place updates on the model's boundary settings
  > and prints a success message upon completion.

---


---

## <a id="moosasconstant-rb"></a>MoosasConstant.rb


---

## <a id="moosasdayligt-rb"></a>MoosasDayligt.rb

### Classes

#### <a id="moosasdayligt-rb-class-moosasdaylight"></a>Class: `MoosasDaylight`

| Method | Type | Parameters |
|--------|------|------------|
| `self.local_analysis_daylight` | Class Method | space_id |
| `self.render_daylight_in_skp` | Class Method | params |
| `self.execute_radiance_bat_script` | Class Method | None |
| `self.assign_result_to_grid` | Class Method | grids |
| `self.export_radiance_geometry` | Class Method | params |
| `self.get_mesh_polygons` | Class Method | mesh, transformation |
| `self.is_glazing` | Class Method | face |
| `self.format_face_text` | Class Method | poly_name, pts, idx |
| `self.get_material_lib` | Class Method | None |
| `self.get_sky` | Class Method | params |
| `self.export_grid_file` | Class Method | grids |
| `self.get_ent_global_transformantion` | Class Method | ent |
| `self.get_transformation_for_instance_path` | Class Method | instance_path |
| `self.collect_occurences` | Class Method | instance |
| `self.traverse_faces` | Class Method | entity, path, &func |
| `self.quick_analysis_ave_daylight_factor` | Class Method | model |
| `self.format_wall_text` | Class Method | poly_name, pts |
| `self.format_glazing_text` | Class Method | id, pts |
| `self.label_sourrouding_shading` | Class Method | None |

##### Method Details

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-local_analysis_daylight"></a>`self.local_analysis_daylight`
- **Type:** Class Method
- **Parameters:** space_id
- **Comments:**
  > Function:
  > Perform a daylight analysis for specified spaces in a SketchUp model using Radiance simulation.
  > The method supports both full-model and single-space analysis, collects user-defined simulation parameters via UI input,
  > generates analysis grids on horizontal faces, exports geometry and grid data for Radiance, executes the simulation,
  > assigns results back to grids, and visualizes the outcome either within SketchUp or via an external HTML interface.
  > Parameters:
  > space_id : Integer
  > Identifier of the space to be analyzed when not analyzing all spaces. This value is used to index into the model's
  > collection of spaces (`$current_model.spaces`). It will be converted to an integer if provided as a string.
  > Returns:
  > None
  > This method does not return a value explicitly. However, it modifies global state by updating `MoosasDaylight.current_grids`
  > with the resulting grid objects containing simulation data. It also triggers visualization either in SketchUp (via colored
  > grids and a scale observer) or in an external web dialog using WebGL rendering.

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-render_daylight_in_skp"></a>`self.render_daylight_in_skp`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > """
  > Function
  > Renders daylight analysis results in the SketchUp model by coloring grids and displaying a scale panel.
  > Parameters
  > params : Array
  > An array containing rendering parameters. Expected structure:
  > - params[2] : String
  > The time period for the simulation.
  > - params[3] : String
  > The sky model type (e.g., "uniform sky" or localized equivalent).
  > - params[4] : Numeric or String
  > Illuminance value, included in description if sky model is overcast/uniform.
  > - params[5] : Numeric
  > Maximum value for the color scale used in rendering.
  > Returns
  > None
  > This method performs side effects: it modifies the SketchUp model by coloring grid entities,
  > updates the selection, and draws a scale panel. No value is returned.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-execute_radiance_bat_script"></a>`self.execute_radiance_bat_script`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Executes a Radiance batch script and manages directory context and error logging.
  > Parameters:
  > None
  > Returns:
  > Boolean: Returns true if the batch script executes successfully, false otherwise.

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-assign_result_to_grid"></a>`self.assign_result_to_grid`
- **Type:** Class Method
- **Parameters:** grids
- **Comments:**
  > Function
  > Assigns simulation results from a radiance output file to corresponding grid cells in a 3D model, calculates illuminance metrics such as daylight satisfaction and uniformity for outer zones, and updates grid attributes accordingly.
  > Parameters
  > grids : Array of Grid objects
  > A collection of grid objects, each containing attribute dictionaries with node layout information. The method reads radiant flux values (in lux) and assigns them to the respective nodes within each grid. Each grid is expected to have an attribute dictionary named "grid" that includes a "nodes" key representing a 2D array indicating active or inactive nodes.
  > Returns
  > Integer
  > The computed value range for illuminance visualization, derived from the 80th percentile of all radiant values, rounded up to the nearest multiple of 500. This value is used for consistent scaling across visualizations.

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-export_radiance_geometry"></a>`self.export_radiance_geometry`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > """
  > Function
  > export_radiance_geometry
  > Export geometry data from the current model to a Radiance-compatible file format,
  > transforming SketchUp entity coordinates into Radiance input format with unit
  > conversion and material assignment.
  > Parameters
  > params : Hash
  > A dictionary of parameters used to configure the Radiance export, including
  > settings for sky conditions and other environmental parameters. Passed directly
  > to `get_sky` method for generating the sky portion of the Radiance scene.
  > Returns
  > nil
  > This method does not return a value. It performs side effects by writing a `.rad`
  > file to the filesystem at the location specified by `MPath::RAD + 'model.rad'`.
  > Notes
  > - The method retrieves all faces from the current model using `get_all_face`.
  > - Faces marked with type `ENTITY_IGNORE` or those that are deleted are skipped.
  > - Vertex positions are transformed using the face's transformation matrix and
  > converted from inches to meters (via multiplication by 0.0254).
  > - Geometry text is generated via `format_face_text`, incorporating face ID,
  > transformed vertices, and associated material.
  > - The final Radiance file includes sky configuration, material library (from
  > `get_material_lib`), and the formatted geometry.
  > - Output is written to `model.rad` in the directory defined by `MPath::RAD`.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-get_mesh_polygons"></a>`self.get_mesh_polygons`
- **Type:** Class Method
- **Parameters:** mesh, transformation
- **Comments:**
  > """
  > Function
  > Transforms and converts mesh polygons into a list of 3D point coordinates after applying a transformation matrix and unit scaling.
  > Parameters
  > mesh : Mesh
  > A mesh object containing `points` (list of 3D points) and `polygons` (list of polygon indices).
  > Each polygon is assumed to be a triplet of indices referring to the points array.
  > transformation : Geom::Transformation
  > A transformation matrix applied to each point in the mesh to transform their coordinates.
  > Returns
  > Array<Array<Array<Float>>>
  > A nested array structure representing transformed and scaled polygons:
  > - Outer array: one element per polygon.
  > - Middle array: three elements per triangle (assumes triangular polygons).
  > - Inner array: three floats representing the [x, y, z] coordinates in meters,
  > converted from inches using a scale factor of 0.0254.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-is_glazing"></a>`self.is_glazing`
- **Type:** Class Method
- **Parameters:** face
- **Comments:**
  > """
  > Function
  > Determines whether a given face is considered glazed based on its material's alpha value.
  > Parameters
  > face : object
  > A face object that is expected to have a `material` attribute. The material should
  > support an `alpha` property representing its transparency or opacity level.
  > Returns
  > bool
  > True if the face has a material and the material's alpha value is less than
  > the defined threshold (MATERIAL_ALPHA_THRESHOLD); otherwise, False.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-format_face_text"></a>`self.format_face_text`
- **Type:** Class Method
- **Parameters:** poly_name, pts, idx
- **Comments:**
  > """
  > Function
  > Formats a polygon face description text for Radiance simulation using given points and material information.
  > Parameters
  > poly_name : str
  > Name of the polygon, used to identify the specific face in the output text.
  > pts : list of lists or array-like
  > List of 3D points defining the polygon vertices. Each point is an array with x, y, z coordinates.
  > idx : int
  > Index referencing an entry in the global `$rad_lib` array to retrieve category and name for material.
  > Returns
  > str
  > Formatted string representing the Radiance polygon definition, including material name,
  > polygon name, number of coordinates, and vertex positions, each on a new line.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-get_material_lib"></a>`self.get_material_lib`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Generates a formatted string representation of material definitions for Radiance simulation,
  > based on the visible light transmittance (VLT) and other optical properties. The method
  > computes adjusted transmittance values for glass materials using an empirical formula
  > and formats all materials according to Radiance syntax.
  > Parameters:
  > None
  > Returns:
  > str: A newline-separated string containing Radiance-formatted material definitions,
  > including headers, material types (plastic, glass, trans), their optical properties,
  > and proper formatting as required by Radiance. The output is structured with
  > category and material name joined by an underscore, and includes computed tn
  > values for glass based on VLT input.

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-get_sky"></a>`self.get_sky`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > """
  > Function
  > Generate a sky description string based on input parameters and date-time information using the MoosasCIESky model.
  > Parameters
  > params : Array
  > An array containing configuration parameters where:
  > - params[2] : String
  > A date-time string in the format 'YYYY-MM-DD HH:MM:SS'.
  > - params[3] : Integer or Key
  > Index or key used to select a sky type from MoosasCIESky::SKY_TYPE.
  > - params[4] : Float or Numeric
  > A numeric parameter (e.g., luminance or solar angle) used to initialize the sky model.
  > Returns
  > String
  > A generated sky description string produced by the MoosasCIESky model based on the given date and parameters.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-export_grid_file"></a>`self.export_grid_file`
- **Type:** Class Method
- **Parameters:** grids
- **Comments:**
  > """
  > Function
  > Export grid data to a formatted text file.
  > Converts a collection of grid objects into a text file where each line represents
  > a 3D point (node) in the grid, scaled from inches to meters (using factor 0.0254),
  > rounded to 5 decimal places, and appended with constant values for additional fields.
  > The output is saved to a predefined path under the name 'grid.input'.
  > Parameters
  > grids : Array
  > An array of grid objects. Each grid must support the `get_attribute` method
  > to retrieve node data under the key "grid" with attribute name "nodes".
  > The nodes are expected to be a nested structure (Array of Arrays) where
  > each node is an array containing at least three numeric values [x, y, z] in inches.
  > Returns
  > nil
  > This method does not return a value. It performs a side effect by writing
  > the processed grid data to a file on disk.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-get_ent_global_transformantion"></a>`self.get_ent_global_transformantion`
- **Type:** Class Method
- **Parameters:** ent
- **Comments:**
  > """
  > Function
  > Computes the global transformation of a given entity by collecting its occurrence paths and determining the corresponding transformation.
  > Parameters
  > ent : Sketchup::Entity
  > The entity for which the global transformation is to be computed. Must be a valid SketchUp model entity.
  > Returns
  > Geom::Transformation
  > The global transformation matrix representing the cumulative transformation of the entity in the model context.
  > Returns nil if no instance path is found or if transformation computation fails.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-get_transformation_for_instance_path"></a>`self.get_transformation_for_instance_path`
- **Type:** Class Method
- **Parameters:** instance_path
- **Comments:**
  > """
  > Function
  > Computes the cumulative transformation matrix for a given instance path by multiplying
  > transformations of all valid instances in the path.
  > Parameters
  > instance_path : Array<Object>
  > An array representing a path of objects, typically from a component hierarchy.
  > Only objects that respond to the `transformation` method (e.g., ComponentInstance)
  > are considered in the transformation calculation. Objects like Model or DrawingElement,
  > which do not have transformations, are filtered out.
  > Returns
  > Geom::Transformation
  > The combined transformation obtained by successively applying the transformation
  > of each instance in the filtered path. If no valid transformations are found,
  > returns an identity transformation.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-collect_occurences"></a>`self.collect_occurences`
- **Type:** Class Method
- **Parameters:** instance
- **Comments:**
  > """
  > Function
  > collect_occurences
  > Collects all instance occurrence paths from the given component instance
  > up to the top-level model in a SketchUp model hierarchy. Traverses upward
  > through parent instances using a breadth-first search approach.
  > Parameters
  > instance : Sketchup::ComponentInstance
  > The starting component instance from which to collect all occurrence paths.
  > This instance is expected to be part of a component hierarchy within a SketchUp model.
  > Returns
  > Array<Array<Sketchup::ComponentInstance>>
  > An array of paths, where each path is an array of component instances
  > representing the hierarchical chain from the top-level model down to the
  > target instance. Each path starts with an instance at the root level
  > (immediate child of the model) and ends with the input instance.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-traverse_faces"></a>`self.traverse_faces`
- **Type:** Class Method
- **Parameters:** entity, path, &func
- **Comments:**
  > """
  > Function
  > Recursively traverses a hierarchy of SketchUp entities to find and process all Face objects.
  > This method walks through groups, component instances, and collections of entities, applying
  > a given function to each Face encountered. The traversal maintains the ancestral path to each
  > face, which can be passed to the provided function for context.
  > Parameters
  > entity : Sketchup::Face or Sketchup::Group or Sketchup::ComponentInstance or Sketchup::Entities or Sketchup::Selection or Enumerable
  > The entity to traverse. Can be a single face, group, component instance, or a collection
  > of entities (such as an Entities container, Selection, or any Enumerable object).
  > path : Array, optional, default: []
  > A list representing the ancestral path from the root to the current container.
  > Used internally during recursion to track the nesting of groups and components.
  > func : Proc or lambda
  > A callable object (block) that will be invoked for each Sketchup::Face found.
  > The block may accept either one argument (the face) or two arguments (the face and the path).
  > Returns
  > None
  > This method does not return a value. It is used for side effects via the provided block.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-quick_analysis_ave_daylight_factor"></a>`self.quick_analysis_ave_daylight_factor`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > Function
  > Calculate the average daylight factor for each space in a building model using a simplified quick analysis method.
  > The daylight factor is calculated based on window area, window-to-wall ratio (WWR), light transmittance,
  > and floor area. A maximum cap of 100% is applied to the resulting daylight factor.
  > Parameters
  > model : OpenStudio::Model::Model
  > The OpenStudio building model containing spaces and their associated geometry and envelope properties.
  > Returns
  > Array<Array<Numeric, Numeric>>
  > An array of arrays, where each sub-array contains two elements:
  > - df (Numeric): The calculated daylight factor (%) for the space, capped at 100%.
  > - floor_area (Numeric): The floor area (m²) of the corresponding space.

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-format_wall_text"></a>`self.format_wall_text`
- **Type:** Class Method
- **Parameters:** poly_name, pts
- **Comments:**
  > """
  > Function
  > Formats a wall sketch description as a string in a custom text format for a given polygon name and list of 3D points.
  > Parameters
  > poly_name : str
  > The name of the polygon, used to identify the sketch_wall command (note: appears unused in current implementation).
  > pts : list of lists or array-like
  > A list of 3D points, where each point is an array or list containing three numeric values [x, y, z].
  > Returns
  > str
  > A formatted string representing the wall sketch, starting with a header line specifying the polygon type,
  > identifier, zero offsets, and total number of coordinates (3 per point), followed by indented lines for each point's x, y, z values.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-format_glazing_text"></a>`self.format_glazing_text`
- **Type:** Class Method
- **Parameters:** id, pts
- **Comments:**
  > """
  > Function
  > Formats glazing geometry data into a text representation for use in simulation input.
  > Parameters
  > id : int or string
  > Identifier for the glazing element, used to label the polygon in the output text.
  > pts : array_like of shape (N, 3)
  > List of 3D points defining the vertices of the glazing polygon. Each point is an array/tuple containing x, y, z coordinates.
  > Returns
  > string
  > Formatted string representing the glazing polygon in 'sketch_win' format, including:
  > - Header line with keyword, ID, two zero fields, and total number of coordinate values (3 per point).
  > - Subsequent lines listing each vertex's x, y, z coordinates indented by three spaces.
  > """

---

###### <a id="moosasdayligt-rb-class-moosasdaylight-method-self-label_sourrouding_shading"></a>`self.label_sourrouding_shading`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Placeholder method intended for defining or processing label surrounding shading logic within a class context. Currently contains no implementation.
  > Parameters:
  > None
  > Returns:
  > None

---


---


---

## <a id="moosasenergy-rb"></a>MoosasEnergy.rb

### Classes

#### <a id="moosasenergy-rb-class-moosasenergy"></a>Class: `MoosasEnergy`

| Method | Type | Parameters |
|--------|------|------------|
| `self.analysis` | Class Method | model, building_type, require_radiation |
| `self.calculate_orientation` | Class Method | n |
| `self.non` | Class Method | x |

##### Method Details

###### <a id="moosasenergy-rb-class-moosasenergy-method-self-analysis"></a>`self.analysis`
- **Type:** Class Method
- **Parameters:** model, building_type, require_radiation
- **Comments:**
  > Function
  > Perform energy analysis on a building model based on weather data and space geometry, optionally calculating solar radiation.
  > This method computes thermal loads for cooling, heating, and lighting by analyzing each space's envelope (walls, windows, roof, etc.),
  > and invokes an external energy simulation executable to generate results. Output is structured into totals, per-space breakdowns,
  > and monthly load profiles.
  > Parameters
  > model : Model
  > The building model containing spaces, weather data, and settings. Must have valid `spaces`, `weather`, and associated attributes.
  > building_type : str
  > Specifies the type of building. Used to determine which energy simulation executable to invoke:
  > if matching localized "居住建筑" or "Residence", uses residential energy simulator; otherwise uses public/commercial.
  > require_radiation : bool
  > If true, skips internal radiation calculation and assumes radiation values are already present in space settings.
  > If false, triggers zone-level solar radiation computation via `calculate_zone_radation` for each space.
  > Returns
  > e_data : dict
  > A dictionary containing the following keys:
  > - "total": Array of three floats representing total annual cooling, heating, and lighting energy (in kWh).
  > - "spaces": Array of arrays, each representing a space with elements:
  > [cooling_energy, heating_energy, lighting_energy, total_energy, normalized_area_factor, zone_name],
  > sorted by total energy consumption.
  > - "months": Array of arrays, each representing monthly energy loads (cooling, heating, lighting) over the year.
  > - "area": Array of normalized area factors for each space, calculated as scaled proportional floor areas raised to 0.2 power.

---

###### <a id="moosasenergy-rb-class-moosasenergy-method-self-calculate_orientation"></a>`self.calculate_orientation`
- **Type:** Class Method
- **Parameters:** n
- **Comments:**
  > """
  > Function
  > calculate_orientation
  > Calculate the orientation angle in degrees from a 2D vector.
  > This method computes the clockwise angle from the negative x-axis to the given 2D vector `n`,
  > measured in degrees and normalized to the range [0, 360). The angle is calculated using
  > the arccosine of the x-component divided by the magnitude of the vector, then adjusted
  > based on the y-component to determine the correct quadrant.
  > Parameters
  > n : Array<Numeric>
  > A two-element array representing a 2D vector, where `n[0]` is the x-component
  > and `n[1]` is the y-component. The vector should not be zero.
  > Returns
  > Integer
  > The orientation angle in degrees, as an integer in the range [0, 360).
  > Returns 0 if the computed angle is exactly 360.
  > """

---

###### <a id="moosasenergy-rb-class-moosasenergy-method-self-non"></a>`self.non`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Returns the input value if it is positive, otherwise returns zero.
  > Parameters:
  > x : numeric
  > The input number to be evaluated. Can be an integer or float.
  > Returns:
  > numeric
  > Returns `x` if `x` is greater than 0; otherwise, returns 0.

---


---


---

## <a id="moosasfoam-rb"></a>MoosasFoam.rb

### Classes

#### <a id="moosasfoam-rb-class-moosasfoam"></a>Class: `MoosasFoam`

| Method | Type | Parameters |
|--------|------|------------|
| `self.analysis` | Class Method | None |
| `self.airflow_simulation` | Class Method | space, grid_size, number_parallel |
| `self.input_room` | Class Method | vertices, normal |
| `self.input_domain` | Class Method | vx, vy, vz |
| `self.input_windows` | Class Method | wall, glazings, normal |
| `self.input_vels` | Class Method | glazings, prefix, n, airVel |
| `self.output_domain` | Class Method | grid_size |
| `self.mkdir` | Class Method | None |
| `self.generate_0` | Class Method | None |
| `self.generate_constant` | Class Method | None |
| `self.generate_system` | Class Method | grid_size, number_parallel |
| `self.run` | Class Method | number_parallel |
| `self.view` | Class Method | None |

##### Method Details

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-analysis"></a>`self.analysis`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > analysis
  > Perform CFD (Computational Fluid Dynamics) simulation on a selected space using airflow_simulation
  > with predefined grid size and number of parallel processes, measure execution time,
  > output simulation duration or error message, and invoke visualization via ParaView.
  > Parameters
  > None :
  > This method does not take any parameters. It uses global variables `$current_model` and
  > `$space_select_index` to access the current building model and the index of the selected space.
  > Returns
  > None :
  > This method does not return a value. It outputs timing information or error messages to stdout
  > and triggers a visualization process as a side effect.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-airflow_simulation"></a>`self.airflow_simulation`
- **Type:** Class Method
- **Parameters:** space, grid_size, number_parallel
- **Comments:**
  > Function
  > Perform airflow simulation for a given space using OpenFOAM via blueCFD-Core.
  > This method checks for the presence of blueCFD-Core installation, validates the spatial configuration
  > (e.g., windows, walls), converts the 3D space geometry into STL format, sets up boundary conditions
  > including wind velocity from external data, and generates a complete OpenFOAM case directory structure.
  > It then executes the simulation in parallel if specified.
  > Parameters
  > space : object
  > A spatial object representing the room or building zone to simulate. Must contain geometric
  > components such as floors, ceilings, bounds (outer boundaries), walls, and glazings (windows/doors).
  > The object is expected to have methods and properties like `ceils`, `floor`, `bounds`, `is_outer`, etc.
  > grid_size : float or int
  > Specifies the mesh resolution (cell size) used in the OpenFOAM simulation. Controls the level of
  > detail in the computational fluid dynamics (CFD) mesh.
  > number_parallel : int
  > Number of processor cores to use for parallel execution of the OpenFOAM solver. Must be a positive integer.
  > Returns
  > bool
  > Returns True if the simulation setup and execution are initiated successfully.
  > Returns False if any prerequisite fails, such as missing blueCFD installation, invalid geometry,
  > insufficient windows, or incorrect file paths.

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-input_room"></a>`self.input_room`
- **Type:** Class Method
- **Parameters:** vertices, normal
- **Comments:**
  > Function
  > Processes a list of vertices and a normal vector to generate triangulated faces for a 3D room surface,
  > transforming coordinates into inches and using Delaunay triangulation to compute the mesh.
  > The resulting triangular faces are stored in the class variable `@room`.
  > Parameters
  > vertices : Array<Vertex>
  > An array of vertex objects, each containing a `position` attribute (array of x, y, z coordinates).
  > normal : Array<Float>
  > A three-element array representing the normal vector of the surface (e.g., ceiling or floor).
  > Used to determine coordinate projection and domain input.
  > Returns
  > nil
  > This method does not return a value. It modifies the class variable `@room` by appending
  > triangular face data constructed from the input vertices and normal vector.
  > 获取坐标索引（如顶面垂直于z轴，则取x,y坐标用作三角剖分，即0,1）

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-input_domain"></a>`self.input_domain`
- **Type:** Class Method
- **Parameters:** vx, vy, vz
- **Comments:**
  > """
  > Function
  > Updates the domain bounds based on the transformed input vector components.
  > This method applies a 2D rotation transformation to the (vx, vy) components
  > using an angle stored in the instance variable @domain[6], then checks and
  > updates the minimum and maximum bounds for the x, y, and z axes stored in
  > @domain. The updated domain reflects the new extremal values after rotation.
  > Parameters
  > vx : Float
  > The x-component of the input vector before rotation.
  > vy : Float
  > The y-component of the input vector before rotation.
  > vz : Float
  > The z-component of the input vector (unaffected by rotation).
  > Returns
  > None
  > This method modifies the instance variable @domain in place and does not return a value.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-input_windows"></a>`self.input_windows`
- **Type:** Class Method
- **Parameters:** wall, glazings, normal
- **Comments:**
  > Function
  > Processes wall and glazing geometry to perform Delaunay triangulation on the wall surface,
  > separates triangular faces belonging to windows, and organizes them into room and window-specific structures.
  > Parameters
  > wall : Object
  > A wall object containing face geometry; used to extract vertices for triangulation.
  > glazings : Array
  > An array of glazing (window) objects, each with face geometry; used to identify window regions on the wall.
  > normal : Array[Numeric]
  > A 3-element array representing the normal vector of the wall plane; used to determine coordinate projection
  > for 2D triangulation and to label resulting faces.
  > Returns
  > nil
  > This method does not return a value. It modifies instance variables `@room` and `@windows`:
  > - `@room`: Appends triangular face data not associated with any window.
  > - `@windows`: Appends arrays of triangular face data corresponding to each individual window.
  > 获取坐标索引

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-input_vels"></a>`self.input_vels`
- **Type:** Class Method
- **Parameters:** glazings, prefix, n, airVel
- **Comments:**
  > Function
  > Set input air velocity components for glazing surfaces based on direction and magnitude.
  > Given a list of glazing elements, a naming prefix, a normalized direction vector, and a hash of air velocities,
  > this method computes the 2D velocity components (x and y) at the midpoint of each glazing face. The computed
  > velocities are stored in the instance variable `@vels` as formatted strings. Negative velocities (indicating
  > inflow) are decomposed using the direction vector and recorded; positive or zero velocities (outflow) result
  > in an empty string entry.
  > Parameters
  > glazings : Array<OpenStudio::Model::SubSurface>
  > List of glazing (subsurface) objects representing windows or openings.
  > prefix : String
  > String prefix used to form the key when looking up velocity values in the airVel hash.
  > n : Array<Numeric>
  > Two-element array representing the in-plane direction vector [nx, ny]. This will be normalized internally.
  > airVel : Hash<String, Float>
  > Hash mapping string keys (formed as 'prefix,midpoint') to air velocity values. A negative value indicates inflow.
  > Returns
  > None
  > This method does not return a value. It modifies the instance variable `@vels` by appending formatted
  > velocity component strings (or empty strings for outflow conditions).

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-output_domain"></a>`self.output_domain`
- **Type:** Class Method
- **Parameters:** grid_size
- **Comments:**
  > """
  > Function
  > Generate a list of formatted 3D coordinate strings representing the domain boundaries
  > after applying a rotational transformation, followed by grid resolution values.
  > The method computes the eight corner points of a 3D bounding box defined by `@domain`,
  > expands the bounds slightly (by ±0.02), applies a rotation in the XY-plane based on
  > an angle derived from `@domain[6]`, rounds coordinates to two decimal places, and
  > formats them as space-separated strings. Finally, it appends the number of grid
  > divisions along each axis based on `grid_size`.
  > Parameters
  > grid_size : Float
  > The size of each grid cell used to compute the number of divisions along
  > the x, y, and z axes. Must be positive.
  > Returns
  > Array<String>
  > An array of nine strings. The first eight elements are transformed 3D corner
  > coordinates in the format "x y z", rounded to two decimal places. The ninth
  > element is the concatenation of the number of grid divisions in x, y, and z
  > directions, also separated by spaces.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-mkdir"></a>`self.mkdir`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Executes the mkdir command in a specified directory to create a new directory based on input path.
  > Parameters
  > None
  > This is a class method that does not take any arguments.
  > Returns
  > Boolean
  > Returns true if the system call to 'mkdir.exe' executes successfully, false otherwise.
  > Note: The actual return value depends on the behavior of the `system` call and the external executable.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-generate_0"></a>`self.generate_0`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Generates OpenFOAM field files for initial conditions (0th time step) based on velocity data and stores them in a specified directory.
  > Parameters
  > None
  > This is a class method with no parameters. It uses class variables `@vels` (velocity data) and `@windows` (window objects) to generate field files.
  > Returns
  > nil
  > This method does not return a value. It performs file I/O operations to write OpenFOAM input files.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-generate_constant"></a>`self.generate_constant`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > generate_constant
  > Generates and writes several constant configuration files required for OpenFOAM simulation setup.
  > These files include the STL surface mesh of the indoor environment, gravitational settings,
  > transport properties, and turbulence properties.
  > Parameters
  > None
  > This is a class method with no parameters. It uses class variables @room and @windows
  > to generate the necessary output files.
  > Returns
  > nil
  > This method does not return any value. Its primary effect is writing files to the specified directory.
  > """

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-generate_system"></a>`self.generate_system`
- **Type:** Class Method
- **Parameters:** grid_size, number_parallel
- **Comments:**
  > Function:
  > Generates OpenFOAM case setup files for a ventilation simulation in a foam domain.
  > This method creates necessary dictionary files for meshing, solver control, parallel
  > decomposition, and numerical schemes based on the provided grid size and number of
  > parallel processes.
  > Parameters:
  > grid_size : Integer or Array-like
  > Specifies the resolution or cell density for the computational domain.
  > Passed to `output_domain` to compute physical domain bounds.
  > number_parallel : Integer
  > Number of subdomains for parallel computation, used to generate decomposeParDict.
  > Returns:
  > nil
  > This method does not return a value. It performs file I/O operations to write
  > multiple OpenFOAM configuration files to the specified data path.

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-run"></a>`self.run`
- **Type:** Class Method
- **Parameters:** number_parallel
- **Comments:**
  > Function:
  > Executes a series of OpenFOAM simulation commands by generating and running a batch script.
  > This method sets up the environment, runs meshing and solver processes, and handles
  > post-processing tasks such as reconstruction of results. The execution is performed
  > in a specified directory using Windows-style batch commands.
  > Parameters:
  > number_parallel : int
  > The number of processor cores to use for the parallel execution of the `simpleFoam` solver.
  > This value is passed to the `mpirun` command via the `-np` option.
  > Returns:
  > bool
  > Returns true if the system call to execute 'run.bat' succeeds (i.e., the batch file is
  > launched successfully), false otherwise. Note that this return value reflects only the
  > success of launching the batch script, not the success of the individual commands within it.

---

###### <a id="moosasfoam-rb-class-moosasfoam-method-self-view"></a>`self.view`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Executes a batch script to view a foam file by writing the filename to a batch script and running it.
  > Parameters:
  > None
  > Returns:
  > Boolean or nil: Returns true if the system command executes successfully, false if the command fails,
  > or nil if the command cannot be executed. The exact return value depends on the underlying system call behavior.

---

#### <a id="moosasfoam-rb-class-foamfile"></a>Class: `FoamFile`

| Method | Type | Parameters |
|--------|------|------------|
| `self.generate_epsilon` | Class Method | vels |
| `self.generate_k` | Class Method | vels |
| `self.generate_nut` | Class Method | vels |
| `self.generate_p` | Class Method | vels |
| `self.generate_U` | Class Method | vels |
| `self.generate_stl` | Class Method | room, windows |
| `self.generate_g` | Class Method | None |
| `self.generate_transportProperties` | Class Method | None |
| `self.generate_turbulenceProperties` | Class Method | None |
| `self.generate_blockMeshDict` | Class Method | domain |
| `self.generate_controlDict` | Class Method | None |
| `self.generate_decomposeParDict` | Class Method | number_parallel |
| `self.generate_fvSchemes` | Class Method | None |
| `self.generate_fvSolution` | Class Method | None |
| `self.generate_snappyHexMeshDict` | Class Method | win_num, locationInMesh |
| `self.generate_surfaceFeatureExtractDict` | Class Method | None |

##### Method Details

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_epsilon"></a>`self.generate_epsilon`
- **Type:** Class Method
- **Parameters:** vels
- **Comments:**
  > Function:
  > Generates a string representation of an OpenFOAM epsilon file based on given velocity data.
  > The output defines boundary conditions for the turbulence dissipation rate (epsilon) field,
  > using wall functions for room boundaries and either inletOutlet or fixedValue conditions
  > for window boundaries depending on whether velocity data is present.
  > Parameters:
  > vels : Array<Array<Numeric>>
  > A nested array where each sub-array corresponds to velocity data for a window.
  > If a sub-array is empty, it indicates no velocity data is available for that window,
  > resulting in an 'inletOutlet' boundary condition; otherwise, a 'fixedValue' condition is used.
  > Returns:
  > String
  > A formatted string representing the complete epsilon field file in OpenFOAM format,
  > with appropriate boundary conditions for each window and the room, joined by newlines.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_k"></a>`self.generate_k`
- **Type:** Class Method
- **Parameters:** vels
- **Comments:**
  > Function
  > Generates a string representation of an OpenFOAM field file for turbulent kinetic energy (k)
  > based on the given velocity boundary conditions. The output is formatted as a FoamFile
  > with appropriate boundary field settings for walls, inlets, and outlets.
  > Parameters
  > vels : Array<Array<Numeric>>
  > A nested array where each sub-array corresponds to velocity data for a boundary patch.
  > If a sub-array is empty, the corresponding boundary is treated as an inlet/outlet;
  > otherwise, it is treated as a fixed value boundary.
  > Returns
  > String
  > A formatted string representing the complete k field file in OpenFOAM format,
  > with each line separated by a newline character. The file includes header information,
  > dimensions, internal field setting, and boundary field definitions with appropriate
  > boundary condition types and values.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_nut"></a>`self.generate_nut`
- **Type:** Class Method
- **Parameters:** vels
- **Comments:**
  > Function:
  > Generates a OpenFOAM field file for the turbulent viscosity (nut) based on the number of velocity entries.
  > Constructs a configuration file with predefined header and boundary conditions, then appends
  > boundary patches for each window corresponding to the input velocity array.
  > Parameters:
  > vels : Array
  > An array representing velocity values, where each element corresponds to a window.
  > The length of this array determines how many 'window_' boundary patches are generated.
  > Returns:
  > String
  > A formatted string representing the complete nut field file content, with each line
  > separated by a newline character. The file includes FoamFile header, dimensions,
  > internal field, and boundary field definitions with appropriate boundary conditions.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_p"></a>`self.generate_p`
- **Type:** Class Method
- **Parameters:** vels
- **Comments:**
  > Function:
  > Generates a string representation of a OpenFOAM field file (e.g., 'p') with specified boundary conditions
  > based on the presence of velocity data for each window. The file defines a scalar field with zeroGradient
  > or fixedValue boundary conditions depending on whether velocities are present.
  > Parameters:
  > vels : Array<Array<Numeric>>
  > A nested array where each sub-array corresponds to velocity data for a window.
  > If a sub-array is empty, it indicates no velocity data, leading to a fixedValue boundary condition
  > with value 0; otherwise, a zeroGradient condition is applied.
  > Returns:
  > String
  > A formatted string representing the complete OpenFOAM field file content,
  > with each line separated by a newline character. The output includes FoamFile header,
  > dimensions, internal field, and boundary field definitions with appropriate
  > boundary conditions for each window.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_u"></a>`self.generate_U`
- **Type:** Class Method
- **Parameters:** vels
- **Comments:**
  > Function:
  > Generates a string representation of a velocity field file (U) in OpenFOAM format based on given velocity values for windows.
  > Parameters:
  > vels : Array<Array<String>>
  > An array where each element is an array of strings representing velocity components (e.g., ["1.5", "0.0", "0.0"])
  > for each window boundary. If a sub-array is empty, the corresponding boundary uses inletOutlet type with zero velocity;
  > otherwise, it uses fixedValue with the specified uniform velocity.
  > Returns:
  > String
  > A formatted string representing the OpenFOAM velocity field file (U), including FoamFile header, dimensions,
  > internal field, and boundary field definitions for 'room' and dynamically named 'window_i' patches.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_stl"></a>`self.generate_stl`
- **Type:** Class Method
- **Parameters:** room, windows
- **Comments:**
  > Function
  > Generate an STL (Stereolithography) file content as a string representing a 3D room and its windows.
  > The output is formatted in ASCII STL format, defining solid objects with triangular facets,
  > including normal vectors and vertices for each triangle.
  > Parameters
  > room : Array of Array of String
  > A collection of triangular facets representing the geometry of the room.
  > Each element is an array containing three elements: [normal, vertex1, vertex2, vertex3],
  > where each vertex is a space-separated string of coordinates (e.g., "x y z"),
  > and normal is the unit normal vector of the triangle.
  > windows : Array of Array of Array of String
  > A nested collection where each sub-array represents the triangular facets of a window.
  > Structure is analogous to `room`, with each window containing multiple triangles,
  > each defined by a normal and three vertices.
  > Returns
  > String
  > A single string containing the complete ASCII STL format representation of the room and all windows,
  > with each line separated by a newline character (`\n`). The room is named "solid room",
  > and each window is named sequentially as "solid window_1", "solid window_2", etc.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_g"></a>`self.generate_g`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Generates a formatted string representing the gravity field file (g) for OpenFOAM.
  > This method constructs a list of strings that conform to the OpenFOAM FoamFile
  > format for a uniformDimensionedVectorField, specifically used to define gravitational
  > acceleration in simulation settings. The output is joined into a single string
  > with newline separators.
  > Parameters
  > None
  > This is a class method with no parameters.
  > Returns
  > str
  > A string containing the formatted OpenFOAM gravity field definition,
  > with each line separated by a newline character. The string includes
  > the FoamFile header, dimensions, and gravitational vector value (0 0 -9.81).
  > """

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_transportproperties"></a>`self.generate_transportProperties`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Generates a formatted string representing OpenFOAM transportProperties dictionary.
  > Parameters:
  > None
  > Returns:
  > str: A newline-separated string containing the OpenFOAM transportProperties configuration,
  > including version, format, class, location, object name, and physical properties
  > such as transport model, kinematic viscosity (nu), thermal expansion coefficient (beta),
  > reference temperature (TRef), Prandtl number (Pr), turbulent Prandtl number (Prt),
  > and specific heat capacity (Cp0).

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_turbulenceproperties"></a>`self.generate_turbulenceProperties`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Generates the content for the `turbulenceProperties` dictionary file used in OpenFOAM simulations.
  > This file specifies the turbulence model settings, including the simulation type, RAS (Reynolds-Averaged Simulation) model,
  > and associated parameters such as model enablement and coefficient output.
  > Parameters
  > None
  > Returns
  > String
  > A formatted string representing the `turbulenceProperties` dictionary, with each line separated by a newline character.
  > The string includes the FoamFile header, simulationType, and RAS model configuration using RNGkEpsilon.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_blockmeshdict"></a>`self.generate_blockMeshDict`
- **Type:** Class Method
- **Parameters:** domain
- **Comments:**
  > Function:
  > Generates the content of a blockMeshDict file used in OpenFOAM for defining a computational mesh block.
  > The method constructs a list of formatted strings representing the dictionary entries, including
  > vertices, blocks, edges, boundary patches, and merge patch pairs, based on the provided domain configuration.
  > Parameters:
  > domain : Array[String]
  > An array of 9 string values representing:
  > - domain[0] to domain[7]: Coordinates of the 8 vertices of the hexahedral block in (x y z) format.
  > - domain[8]: Mesh density as a tuple (nx ny nz) specifying the number of cells in each direction.
  > Returns:
  > String
  > A newline-separated string containing the complete blockMeshDict file content formatted according
  > to OpenFOAM's syntax, including FoamFile header, geometry definitions, block structure,
  > grading, boundary conditions, and empty mergePatchPair section.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_controldict"></a>`self.generate_controlDict`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Generates a OpenFOAM control dictionary file (controlDict) as a formatted string.
  > This dictionary controls the simulation parameters such as start time, end time,
  > time step, output settings, and runtime modifiability for solvers like simpleFoam.
  > Parameters:
  > None
  > Returns:
  > str: A string representing the complete controlDict file content, with each line
  > separated by a newline character. The string includes the FoamFile header,
  > application settings, time control parameters, output configuration,
  > and function objects placeholder.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_decomposepardict"></a>`self.generate_decomposeParDict`
- **Type:** Class Method
- **Parameters:** number_parallel
- **Comments:**
  > """
  > Function
  > Generates the content of a decomposeParDict file used in OpenFOAM for parallel decomposition.
  > This method constructs a configuration file as a string that specifies parameters for domain decomposition,
  > enabling parallel execution in OpenFOAM simulations. The generated dictionary defines the number of subdomains
  > and the decomposition method.
  > Parameters
  > number_parallel : Integer
  > The number of parallel processes (subdomains) into which the computational domain will be divided.
  > Must be a positive integer.
  > Returns
  > String
  > A formatted string representing the complete decomposeParDict file content, including FoamFile header,
  > numberOfSubdomains setting, and decomposition method (set to 'scotch').
  > """

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_fvschemes"></a>`self.generate_fvSchemes`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > generate_fvSchemes
  > Generates a list of strings representing the OpenFOAM fvSchemes dictionary file content, which defines discretization schemes for numerical solution of partial differential equations in computational fluid dynamics simulations. The output is formatted as an OpenFOAM dictionary with standard schemes for ddt, gradient, divergence, Laplacian, interpolation, and surface normal gradient terms.
  > Parameters
  > None
  > Returns
  > String
  > A string containing the complete fvSchemes dictionary content with each line separated by newline characters. The string includes proper FoamFile header and scheme specifications for steady-state incompressible flow simulations, using bounded and limited schemes to ensure stability.
  > """

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_fvsolution"></a>`self.generate_fvSolution`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Generates the content of an OpenFOAM fvSolution configuration file as a newline-separated string.
  > This dictionary defines solver settings for different fields (e.g., pressure, velocity, turbulence)
  > and solution algorithms such as SIMPLE and relaxation factors used during the simulation.
  > Parameters
  > None
  > Returns
  > String
  > A formatted string representing the fvSolution file content, with each line separated by a newline character.
  > The content includes solver configurations for p, U, k, epsilon, SIMPLE algorithm settings,
  > and relaxation factors for stable convergence in CFD simulations.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_snappyhexmeshdict"></a>`self.generate_snappyHexMeshDict`
- **Type:** Class Method
- **Parameters:** win_num, locationInMesh
- **Comments:**
  > Function
  > Generates the content of a `snappyHexMeshDict` file used in OpenFOAM for mesh generation,
  > configuring parameters for castellated meshing, snapping, layer addition, and mesh quality control.
  > The method dynamically includes window regions based on input count and sets the locationInMesh point.
  > Parameters
  > win_num : Integer
  > The number of windows to include in the geometry and refinement surfaces.
  > Used to generate entries for each window (e.g., window_1, window_2, ...) in both the geometry
  > and refinementSurfaces sections.
  > locationInMesh : String
  > A string representing the coordinates (in vector format, e.g., "1 2 3") of a point inside
  > the fluid region, required by snappyHexMesh to determine which cells to keep during meshing.
  > Returns
  > String
  > A formatted string containing the complete `snappyHexMeshDict` dictionary content,
  > with each configuration line separated by a newline character (`\n`). This output is suitable
  > for direct writing to the system/snappyHexMeshDict file in an OpenFOAM case directory.

---

###### <a id="moosasfoam-rb-class-foamfile-method-self-generate_surfacefeatureextractdict"></a>`self.generate_surfaceFeatureExtractDict`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Generates a string representation of a surfaceFeatureExtractDict file used in OpenFOAM for defining parameters to extract features from a surface geometry.
  > Parameters:
  > None
  > Returns:
  > str: A newline-separated string containing the formatted dictionary entries for surface feature extraction configuration in OpenFOAM.

---

#### <a id="moosasfoam-rb-class-foamutil"></a>Class: `FoamUtil`

| Method | Type | Parameters |
|--------|------|------------|
| `self.calculate_deflection` | Class Method | bounds |
| `self.calculate_orientation` | Class Method | n |
| `self.coordinate_index` | Class Method | normal |
| `self.delaunay_triangulation` | Class Method | input |
| `self.calculate_midpoint` | Class Method | vertices |

##### Method Details

###### <a id="moosasfoam-rb-class-foamutil-method-self-calculate_deflection"></a>`self.calculate_deflection`
- **Type:** Class Method
- **Parameters:** bounds
- **Comments:**
  > """
  > Function
  > calculate_deflection
  > Calculates the deflection angle based on the orientation of boundary normals.
  > Iterates through given bounds and returns the first orientation value that is
  > within 45 degrees of the positive x-axis (i.e., <= 45 or >= 315 degrees).
  > If no such orientation is found, returns 0.
  > Parameters
  > bounds : Array
  > An array of boundary objects, each expected to have a `normal` attribute
  > representing the surface normal vector used to compute orientation.
  > Returns
  > Integer or Float
  > The orientation angle in degrees of the first boundary whose orientation
  > is within the acceptable deflection range (<= 45 or >= 315), or 0 if none
  > meet the condition.
  > """

---

###### <a id="moosasfoam-rb-class-foamutil-method-self-calculate_orientation"></a>`self.calculate_orientation`
- **Type:** Class Method
- **Parameters:** n
- **Comments:**
  > """
  > Function
  > calculate_orientation :
  > Calculates the orientation angle (in degrees) of a 2D vector `n` with respect to the negative x-axis,
  > measured clockwise from 0 to 360 degrees. The result is adjusted based on the quadrant in which the vector lies.
  > Parameters
  > n : Array[Numeric]
  > A two-element array representing a 2D vector, where `n[0]` is the x-component and `n[1]` is the y-component.
  > Returns
  > Numeric
  > The orientation angle in degrees, ranging from 0 to 360.
  > The angle is computed counterclockwise from the negative x-axis, then converted to a clockwise bearing.
  > If the resulting angle is exactly 360, it is normalized to 0.
  > """

---

###### <a id="moosasfoam-rb-class-foamutil-method-self-coordinate_index"></a>`self.coordinate_index`
- **Type:** Class Method
- **Parameters:** normal
- **Comments:**
  > """
  > Function:
  > Determines the indices of the two coordinate axes perpendicular to the dominant axis
  > based on the absolute values of a 3D normal vector. The dominant axis is defined as
  > the one with the maximum absolute component in the normal vector.
  > Parameters:
  > normal : Array<Numeric>
  > A 3-element array representing a normal vector [x, y, z]. The method uses the
  > absolute values of these components to determine the dominant axis.
  > Returns:
  > Array<Integer>
  > A 2-element array containing the indices of the two non-dominant coordinate axes,
  > ordered such that they are perpendicular to the dominant axis. Specifically:
  > - Returns [1, 2] if the x-axis (index 0) is dominant,
  > - Returns [0, 2] if the y-axis (index 1) is dominant,
  > - Returns [0, 1] if the z-axis (index 2) is dominant.
  > """

---

###### <a id="moosasfoam-rb-class-foamutil-method-self-delaunay_triangulation"></a>`self.delaunay_triangulation`
- **Type:** Class Method
- **Parameters:** input
- **Comments:**
  > """
  > Function
  > Performs Delaunay triangulation on a given input using an external executable.
  > This method writes the input to a file, invokes an external triangulation program
  > (triangulate.exe), and reads the resulting triangulation output. It then parses
  > the output into an array of triangles, where each triangle is represented by three
  > vertex indices.
  > Parameters
  > input : str
  > A string representing the input data for the triangulation process.
  > This typically contains point coordinates or related geometric data
  > formatted as expected by the external 'triangulate.exe' program.
  > Returns
  > list of list of int
  > A list of triangles, where each triangle is a list of three integers
  > representing the indices of the vertices that form the triangle.
  > The vertex indices are derived from the input point set.
  > """

---

###### <a id="moosasfoam-rb-class-foamutil-method-self-calculate_midpoint"></a>`self.calculate_midpoint`
- **Type:** Class Method
- **Parameters:** vertices
- **Comments:**
  > Function:
  > Calculates the midpoint of a set of 3D vertices by averaging their positions,
  > converting from inches to centimeters, and returns the result as a comma-separated string.
  > Parameters:
  > vertices : Array<Vertex>
  > An array of vertex objects, each having a `position` attribute that is a 3-element array-like
  > structure containing x, y, z coordinates in inches.
  > Returns:
  > String
  > A comma-separated string representing the averaged (x, y, z) coordinates of the input vertices
  > in centimeters, with each coordinate rounded to the nearest integer. Format: "x,y,z".

---


---


---

## <a id="moosasga-rb"></a>MoosasGA.rb

### Classes

#### <a id="moosasga-rb-class-ga"></a>Class: `GA`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | optimizer, num_parameters, x_bounds, population_size, mutation_rate, crossover_rate |
| `init` | Instance Method | None |
| `set_webdialog` | Instance Method | wd |
| `update_generation` | Instance Method | None |
| `round_robin_select` | Instance Method | _R |
| `make_new_pop` | Instance Method | _P |
| `random_choice` | Instance Method | _P |
| `update_view` | Instance Method | _P |
| `self.test` | Class Method | None |

##### Method Details

###### <a id="moosasga-rb-class-ga-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** optimizer, num_parameters, x_bounds, population_size, mutation_rate, crossover_rate
- **Comments:**
  > """
  > Function
  > Initializes a new instance of the optimizer class with specified parameters and settings.
  > Parameters
  > optimizer : Object
  > The optimization algorithm or strategy to be used, typically defining the search behavior.
  > num_parameters : Integer
  > The number of parameters (dimensions) to be optimized in the problem space.
  > x_bounds : Array[Array[Numeric]]
  > A 2D array specifying the lower and upper bounds for each parameter, where each sub-array
  > contains [lower_bound, upper_bound] for the corresponding parameter.
  > population_size : Integer
  > The number of individuals in the population used by the evolutionary algorithm.
  > mutation_rate : Float, optional
  > The probability of mutation occurring in an individual, default is 0.5.
  > crossover_rate : Float, optional
  > The probability of crossover occurring between two individuals, default is 0.5.
  > Returns
  > None
  > This constructor does not return a value but initializes the object's state.
  > """

---

###### <a id="moosasga-rb-class-ga-method-init"></a>`init`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Initialize the population pools for the genetic algorithm.
  > This method creates an initial population of solutions (`_P`) with size
  > twice the specified `@population_size`. Each solution is randomly initialized
  > within the variable bounds, evaluated, and then sorted by objective value.
  > Additional pools `_Q` and `_R` are reset, and the generation counter is set to zero.
  > The model state is backed up before initialization and restored afterward.
  > Parameters
  > None
  > This method does not accept any parameters. It uses instance variables:
  > - @population_size : Integer
  > The desired size of the population.
  > - @optimizer : Object
  > The optimizer instance used to create new solutions.
  > - @num_parameters : Integer
  > The number of decision variables in each solution.
  > - @x_bounds : Array[Array[Numeric]]
  > A 2D array where each sub-array contains [lower_bound, upper_bound]
  > for the corresponding parameter.
  > - $current_model : Global object
  > Represents the global simulation/model state which is backed up and restored.
  > Returns
  > None
  > This method does not return a value. It initializes internal state variables:
  > - @_P : Array[GA_Solution]
  > Initialized and sorted pool of parent solutions.
  > - @_Q : Array
  > Reset to empty array (used for offspring).
  > - @_R : nil
  > Set to nil (typically used for combined population in some algorithms).
  > - @i_generations : Integer
  > Initialized to 0.
  > Also updates external view via `update_view`.
  > """

---

###### <a id="moosasga-rb-class-ga-method-set_webdialog"></a>`set_webdialog`
- **Type:** Instance Method
- **Parameters:** wd
- **Comments:**
  > """
  > Function
  > Sets the web dialog instance for the current object.
  > Parameters
  > wd : Object
  > The web dialog object to be assigned. Expected to be a WebDialog or compatible object.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasga-rb-class-ga-method-update_generation"></a>`update_generation`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Updates the current generation in an evolutionary algorithm by incrementing the generation counter,
  > combining parent and offspring populations, selecting new parents via round-robin selection,
  > generating a new offspring population, and updating the view accordingly.
  > Parameters:
  > None
  > Returns:
  > None
  > Notes:
  > - The method modifies the internal state by incrementing `@i_generations` and updating
  > population arrays `@_P` (parent population) and `@_Q` (offspring population).
  > - Uses `round_robin_select` to select individuals from the combined population `@_R = @_P + @_Q`.
  > - Calls `make_new_pop` to generate a new offspring population after backing up and restoring
  > the global model state via `$current_model`.
  > - Invokes `update_view` to refresh the visualization with the updated parent population.

---

###### <a id="moosasga-rb-class-ga-method-round_robin_select"></a>`round_robin_select`
- **Type:** Instance Method
- **Parameters:** _R
- **Comments:**
  > Function:
  > Perform round-robin selection on a list of candidate solutions based on their objective values,
  > assigning selection probabilities inversely proportional to objective (lower objective = higher chance),
  > then selecting individuals via cumulative probability until the desired population size is reached.
  > Parameters:
  > _R : Array
  > An array of candidate solution objects, each having an `objective` attribute representing its fitness value.
  > Lower objective values indicate better solutions.
  > Returns:
  > _P : Array
  > An array of selected candidate solutions with length equal to `@population_size`.
  > The first `rank_n` elements are the top-ranked candidates; the remaining are selected probabilistically
  > based on normalized and cumulative probabilities derived from their energy (inverse of objective).
  > 排序

---

###### <a id="moosasga-rb-class-ga-method-make_new_pop"></a>`make_new_pop`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > """
  > Function
  > make_new_pop
  > Generates a new population (_Q) through genetic operations of crossover and mutation
  > based on the given parent population (_P). The size of the new population matches
  > that of the parent population.
  > Parameters
  > _P : Array
  > The parent population, represented as an array of solution objects. Each solution
  > object must support methods `crossover`, `mutate`, and `evaluate_solution`.
  > Returns
  > _Q : Array
  > The newly generated population, represented as an array of solution objects.
  > Its length is equal to that of _P. Each individual in _Q is either a result of
  > crossover (and possibly mutation) from two selected parents or remains empty
  > if no operation was performed (though loop ensures full population).
  > """

---

###### <a id="moosasga-rb-class-ga-method-random_choice"></a>`random_choice`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > """
  > Function
  > Selects a random element from the given array.
  > Parameters
  > _P : Array
  > The input array from which a random element will be selected.
  > It should not be empty to avoid potential errors.
  > Returns
  > object
  > A randomly chosen element from the array `_P`.
  > The type of the returned object matches the element type of the array.
  > """

---

###### <a id="moosasga-rb-class-ga-method-update_view"></a>`update_view`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > """
  > Function
  > update_view
  > Update the view with current optimization state and send data to web interface if available.
  > This method processes the current population of solutions, extracts key information,
  > and sends the structured data to a web-based visualization interface. It also prints
  > objective value range for monitoring purposes.
  > Parameters
  > _P : Array
  > An array of solution objects, each containing attributes such as 'objective',
  > 'x' (parameter vector), and 'obj_record' (objective function record/history).
  > Returns
  > nil
  > This method does not return a value. Its primary purpose is side-effect driven:
  > updating the UI and printing progress information.
  > """

---

###### <a id="moosasga-rb-class-ga-method-self-test"></a>`self.test`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Runs a test simulation of a genetic algorithm (GA) optimization process with predefined parameters.
  > Initializes a GA instance with a specific problem name, dimensionality, variable bounds, and population size.
  > Evolves the population over a fixed number of generations by iteratively calling the update_generation method.
  > Parameters:
  > None
  > Returns:
  > None

---

#### <a id="moosasga-rb-class-ga_solution"></a>Class: `GA_Solution`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | optimizer, num_parameters, x_bounds |
| `evaluate_solution` | Instance Method | None |
| `crossover` | Instance Method | other |
| `mutate` | Instance Method | None |
| `normalize` | Instance Method | None |
| `denormalize` | Instance Method | None |
| `evaluate_solution_energy` | Instance Method | None |
| `evaluate_solution_test` | Instance Method | None |

##### Method Details

###### <a id="moosasga-rb-class-ga_solution-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** optimizer, num_parameters, x_bounds
- **Comments:**
  > Function:
  > Initialize a new solution instance with given optimizer, number of parameters, and parameter bounds.
  > Sets up internal state including optimization function mapping, decision variables, normalization,
  > and unique naming. Increments global solution counter for unique identification.
  > Parameters:
  > optimizer : str
  > Name of the optimizer method to be used, which will be mapped to 'self.evaluate_solution'.
  > num_parameters : int
  > Number of decision variables (parameters) in the solution vector.
  > x_bounds : list of tuples
  > Bounds for each parameter in the form [(x1_min, x1_max), (x2_min, x2_max), ...].
  > Returns:
  > None
  > This constructor does not return a value; it initializes instance attributes.

---

###### <a id="moosasga-rb-class-ga_solution-method-evaluate_solution"></a>`evaluate_solution`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution
  > Evaluates the solution by dynamically executing the optimizer function
  > referenced by the instance variable `@optimizer_function_name`.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > Any
  > The return value is the result of evaluating the optimizer function
  > specified in `@optimizer_function_name`. The type and value depend on
  > the definition of that function.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-crossover"></a>`crossover`
- **Type:** Instance Method
- **Parameters:** other
- **Comments:**
  > """
  > Function
  > Perform crossover operation between two genetic algorithm solutions to generate a child solution.
  > Parameters
  > other : GA_Solution
  > The other parent solution used for crossover. It must have the same number of parameters and bounds compatibility.
  > Returns
  > GA_Solution
  > A new child solution resulting from the crossover, where part of the genes comes from the current solution (self)
  > and the rest from the 'other' solution, split at a randomly chosen index.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-mutate"></a>`mutate`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > mutate
  > Randomly selects one gene (parameter) from the individual's parameter array and mutates it by assigning a new
  > random value within the specified bounds for that parameter. This method is typically used in evolutionary
  > algorithms to introduce genetic diversity.
  > Parameters
  > None
  > This method does not take any parameters. It operates on instance variables:
  > - @num_parameters: The total number of parameters (genes) in the individual.
  > - @x: An array representing the current values of the parameters (the individual's genotype).
  > - @x_bounds: A 2D array where each row contains the lower and upper bounds [min, max] for the corresponding parameter.
  > Returns
  > None
  > This method modifies the @x array in place and does not return any value.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-normalize"></a>`normalize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > normalize
  > Normalizes the input parameters to the unit interval [0, 1] based on their respective bounds.
  > If the lower and upper bounds for a parameter are equal, the normalized value is set to the original value.
  > Parameters
  > None
  > This method operates on instance variables:
  > - @x : Array[Numeric]
  > The array of original parameter values to be normalized.
  > - @x_bounds : Array[[Numeric, Numeric]]
  > The array of bound pairs [lower_bound, upper_bound] for each parameter.
  > - @num_parameters : Integer
  > The number of parameters to normalize.
  > - @normal_x : Array[Numeric]
  > The array that will store the normalized parameter values (must be pre-initialized).
  > Returns
  > None
  > This method modifies the instance variable @normal_x in place and does not return a value.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-denormalize"></a>`denormalize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > denormalize
  > Denormalizes the normalized parameter values back to their original scale
  > based on the specified bounds. This method transforms each parameter from
  > its normalized value (typically in [0,1]) to the corresponding real-world
  > value within the given bounds.
  > Parameters
  > None
  > This method does not take any arguments. It operates on instance variables:
  > - @num_parameters : Integer
  > Number of parameters to denormalize.
  > - @x_bounds : Array[Array[Numeric]]
  > An array of [min, max] bounds for each parameter.
  > - @normal_x : Array[Numeric]
  > Array of normalized parameter values (usually in [0, 1]).
  > - @x : Array[Numeric]
  > Output array where denormalized values will be stored.
  > Returns
  > None
  > This method modifies the instance variable @x in place and does not return a value.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-evaluate_solution_energy"></a>`evaluate_solution_energy`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution_energy
  > Evaluates the energy performance of a solution by updating window-to-wall ratios (WWR)
  > on model boundaries based on design variables and computes the total objective value
  > from energy analysis results.
  > Parameters
  > None
  > This method does not take any explicit parameters. It uses instance variables:
  > - @x : Array[Numeric]
  > An array of four numeric values representing WWRs for four directions.
  > - @bounds_in_dir : Array[Array[Boundary]] or nil
  > Stores boundary elements grouped by direction; initialized if nil.
  > - $current_model : Model
  > Global variable representing the current building model to be analyzed.
  > - MoosasEnergy : Module
  > External module used for performing energy analysis.
  > Returns
  > Numeric
  > The computed objective value as the sum of all components in the energy analysis
  > result (`er.total`). This value is stored in `@objective`. The method also updates:
  > - @obj_record : Array[Numeric]
  > Raw energy result components returned by `er.total.to_array()`.
  > - @bounds_in_dir : Array[Array[Boundary]]
  > Lazily initialized list of boundaries grouped by cardinal direction.
  > """

---

###### <a id="moosasga-rb-class-ga_solution-method-evaluate_solution_test"></a>`evaluate_solution_test`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Evaluates the objective function for a given solution in a two-dimensional space.
  > The objective function is defined as the sum of squared differences between
  > the first element of the solution vector and 2, and the second element and 4.
  > Parameters:
  > None (the method uses the instance variable @x, which is expected to be an array of numeric values
  > with at least two elements, and modifies the instance variable @objective)
  > Returns:
  > None (the result is stored in the instance variable @objective)

---


---


---

## <a id="moosasgrid-rb"></a>MoosasGrid.rb

### Classes

#### <a id="moosasgrid-rb-class-moosasgrid"></a>Class: `MoosasGrid`

| Method | Type | Parameters |
|--------|------|------------|
| `self.fit_grids` | Class Method | params, 0.1, 0.01] |
| `self.fit_selection` | Class Method | model, entities, faces, params, auto_mode, ts |
| `self.fit_grid_params` | Class Method | facesToFit, model, entities, params, is_surface, auto_mode, ts |
| `self.fit_grids_for_horizational_face` | Class Method | entities, faces, transformations, params, rendered |
| `self.get_surface` | Class Method | face |
| `self.offset_face` | Class Method | face, dist |
| `self.color_cells` | Class Method | coords, grid, cs, textents |
| `self.color_grid` | Class Method | grid |
| `self.pack_grid_data` | Class Method | grid |
| `self.get_initialised_model_dict` | Class Method | None |

##### Method Details

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-fit_grids"></a>`self.fit_grids`
- **Type:** Class Method
- **Parameters:** params, 0.1, 0.01]
- **Comments:**
  > Function:
  > Generates adaptive grids on selected faces in a SketchUp model based on user-defined parameters.
  > If no faces are selected, prompts the user to select faces. Otherwise, prompts for grid parameters
  > (grid size and offset/reference height) via a dialog box, then creates and returns the generated grid entities.
  > Parameters:
  > params : Array<Float>, optional
  > An array containing default grid parameters.
  > - params[0] : Float, default 1.0 - Grid cell size.
  > - params[1] : Float, default 0.1 - Offset or reference height for grid placement.
  > - params[2] : Float, default 0.01 - Additional parameter (currently unused in logic).
  > These values may be overridden by user input from the dialog box.
  > Returns:
  > Array<Sketchup::DrawingElement> or nil
  > Returns an array of successfully created and non-deleted grid entities (edges or other geometry).
  > If no faces are selected, displays an error message and returns nil.
  > If grid creation fails due to invalid parameters (e.g., inappropriate grid size),
  > error messages are shown, but only successfully created entities up to that point are returned.

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-fit_selection"></a>`self.fit_selection`
- **Type:** Class Method
- **Parameters:** model, entities, faces, params, auto_mode, ts
- **Comments:**
  > """
  > Function
  > fit_selection : class method
  > Fits grid patterns to selected faces in a SketchUp model, distinguishing between curved surfaces and planar face groups.
  > For curved surfaces, grids are fitted per surface; for planar faces, co-planar groups are identified and each group is fitted with a single grid.
  > The method handles both isolated flat faces and those belonging to larger surfaces, applies transformations as needed, and manages model operations safely.
  > Parameters
  > model : Sketchup::Model
  > The SketchUp model in which the operation is performed. Used to manage transactions (start/commit/abort operations) and access model state.
  > entities : Sketchup::Entities
  > The entities collection where new geometry (grids) will be created. Typically belongs to the active context within the model.
  > faces : Array<Sketchup::Face>
  > An array of face objects selected for grid fitting. Modified in place during processing as faces are grouped and removed from consideration.
  > params : Hash
  > A dictionary containing user-defined parameters or settings used during grid creation (e.g., spacing, alignment, projection behavior).
  > auto_mode : bool, optional, default=False
  > If True, enables automated behavior during grid fitting (e.g., automatic parameter selection). Influences how `fit_grid_params` behaves.
  > ts : Sketchup::Transformation, optional, default=None
  > An optional transformation applied during the fitting process. May be used to align coordinate systems or apply offsets.
  > Returns
  > Array<Sketchup::Group or Sketchup::ComponentInstance>
  > A list of newly created grid elements (typically groups or components) that have been fitted to the input faces.
  > These represent the generated grid geometry and can be selected or manipulated afterward.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-fit_grid_params"></a>`self.fit_grid_params`
- **Type:** Class Method
- **Parameters:** facesToFit, model, entities, params, is_surface, auto_mode, ts
- **Comments:**
  > Function
  > Generates a grid fitted to specified faces or surfaces in a SketchUp model, with configurable parameters for spacing, height, and orientation.
  > The method handles both planar faces and curved surfaces, applying transformations to align the grid appropriately and projecting nodes
  > onto the target geometry. It supports automatic mode with additional transformation.
  > Parameters
  > facesToFit : Array<Sketchup::Face>
  > An array of SketchUp Face objects to which the grid will be fitted.
  > model : Sketchup::Model
  > The SketchUp model containing the geometry, used for ray testing and bounds calculation.
  > entities : Sketchup::Entities
  > The entities collection where new groups and geometry will be added.
  > params : Array<Numeric>
  > An array of three numeric parameters:
  > - params[0]: Desired width (in meters) between grid cells.
  > - params[1]: Height (in meters) by which to raise the final grid.
  > - params[2]: Offset distance (in meters) applied to faces before fitting (treated as 0.01m if zero).
  > is_surface : Boolean
  > If true, treats the input faces as part of a curved surface; uses raycasting to project grid nodes onto the surface.
  > If false, assumes planar faces and performs offsetting and classification in 2D after rotation.
  > auto_mode : Boolean, optional, default=False
  > If true, applies an additional transformation (`ts`) to the generated grid nodes before returning.
  > ts : Geom::Transformation, optional
  > A transformation matrix applied to the grid nodes when `auto_mode` is enabled.
  > Returns
  > Sketchup::Group
  > A group object containing the generated grid faces. The group carries attribute metadata including:
  > - "nodes": 2D array of grid node positions (or `false` for invalid positions).
  > - "is_surface": Boolean indicating whether the grid was fitted to a surface.
  > - "norm": The unit normal vector of the fitted faces as a triplet [x, y, z].
  > - "stamp": A unique identifier (time + random number) linking the grid to its source faces for potential refitting.

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-fit_grids_for_horizational_face"></a>`self.fit_grids_for_horizational_face`
- **Type:** Class Method
- **Parameters:** entities, faces, transformations, params, rendered
- **Comments:**
  > Function:
  > Fits grids to horizontal faces in a SketchUp model based on specified parameters. For each face, a grid is generated with nodes projected onto the face plane and optionally raised by a given height. The resulting grids are grouped and added to the model, with options to render them as faces. Selected grids are highlighted in the UI, and metadata about the grid nodes is stored.
  > Parameters:
  > entities : Sketchup::Entities
  > The entities collection to which the grid groups will be added.
  > faces : Array<Sketchup::Face>
  > An array of face objects to fit grids onto. These should be approximately horizontal.
  > transformations : Array<Geom::Transformation>
  > An array of transformation matrices applied to the grid points after projection onto the face planes.
  > params : Array<Float>
  > A two-element array where:
  > - params[0] (Float): Desired cell width in inches, converted to model units.
  > - params[1] (Float): Height by which to raise the grid above the face (in inches).
  > rendered : Boolean, optional
  > If true (default), creates planar faces within the grid group to visualize the cells.
  > Returns:
  > Array<Sketchup::Group>
  > An array of SketchUp group objects, each representing a fitted grid. Each group contains:
  > - Stored attribute "nodes" containing the 2D array of grid node positions (or false for invalid points).
  > - Attribute "is_surface" set to false.
  > Additionally, all generated grids are selected in the active model upon completion.

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-get_surface"></a>`self.get_surface`
- **Type:** Class Method
- **Parameters:** face
- **Comments:**
  > Function:
  > Traverse all faces connected by soft edges starting from a given face and return a collection of visited faces.
  > Parameters:
  > face : Sketchup::Face
  > The initial face from which the traversal begins. Only faces connected via soft edges will be included in the result.
  > Returns:
  > Hash
  > A hash where each key is a unique face object reachable through soft edges, and the corresponding value is the face itself. This structure ensures fast lookup and avoids duplication.

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-offset_face"></a>`self.offset_face`
- **Type:** Class Method
- **Parameters:** face, dist
- **Comments:**
  > Function:
  > Offset a given face by a specified distance, creating a new face with vertices shifted outward or inward
  > based on the original face geometry. The method computes offset points for each vertex using vector math,
  > handles edge cases such as parallel edges, removes duplicate points, and creates a new face if possible.
  > Parameters:
  > face : Sketchup::Face
  > The face to be offset. Must be a valid Sketchup face entity.
  > dist : Fixnum, Float, or Length
  > The distance by which to offset the face. Positive values offset outward, negative values inward.
  > A value of zero or invalid type will result in no offset and return nil.
  > Returns:
  > Sketchup::Face or nil
  > Returns a new face created from the offset points if successful and more than two unique points exist.
  > Returns nil if the input is invalid, no valid offset can be computed, or fewer than three points remain
  > after deduplication.

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-color_cells"></a>`self.color_cells`
- **Type:** Class Method
- **Parameters:** coords, grid, cs, textents
- **Comments:**
  > """
  > Function
  > Color cells in a grid based on associated data values and specified color settings.
  > Given a list of coordinate pairs, this method retrieves the corresponding nodes and data values from a grid structure,
  > computes a representative weight (average, minimum, or maximum) of the cell's vertices, and applies a blended color
  > to the generated face based on a gradient scale. Optionally, it can label the cell with its computed weight.
  > Parameters
  > coords : Array<Array<Integer>>
  > List of [x, y] coordinate pairs indicating the positions of the cell's corners in the grid.
  > grid : Sketchup::Group or Sketchup::ComponentInstance
  > The grid object containing attribute dictionaries with node geometry and result data.
  > cs : Hash, optional
  > Color settings dictionary with keys:
  > - "colorBasis": string ("average", "minimum", "maximum") defining how to compute cell weight.
  > - "numCols": integer number of color bands in the gradient.
  > - "colours": array of color values (e.g., hex strings or Sketchup::Color objects) for gradient.
  > - "maxColVal", "minColVal": float upper and lower value bounds for color mapping.
  > - "maxCol", "minCol": fallback colors if value is outside range (not currently used).
  > Default is @color_setting["sunhour"].
  > textents : Sketchup::Entities, optional
  > Entities collection where text labels will be added. If provided, the computed weight is displayed at the centroid
  > of the face. Default is nil.
  > Returns
  > nil
  > This method does not return a value. It modifies the grid entities by adding a colored face (and optionally a text label)
  > if the cell's vertices are valid.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-color_grid"></a>`self.color_grid`
- **Type:** Class Method
- **Parameters:** grid
- **Comments:**
  > Function:
  > Recreates and colors grid faces in a SketchUp model based on stored attribute dictionary data.
  > Since SketchUp Face objects cannot be directly stored in attribute dictionaries, this method
  > removes existing faces from the grid's entities and recreates them with appropriate colors
  > according to predefined color settings. Supports both quadrilateral and triangular (surface) grids.
  > Parameters:
  > grid : Sketchup::Group
  > The group object representing the grid, which contains an attribute dictionary named "grid"
  > that stores node layout, grid type, and whether it is a surface grid. The group's entities
  > are modified by removing existing faces and adding new colored ones.
  > Returns:
  > None
  > This method does not return a value. It modifies the grid in place by erasing existing face
  > entities and creating new colored faces within a subgroup of the grid's entities.
  > Face objects (which the cells array contains) cannot be passed on via attribute dictionaries,
  > so in order to access faces in the grid in order by coordinates, they are removed and recreated
  > Find all faces and remove them

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-pack_grid_data"></a>`self.pack_grid_data`
- **Type:** Class Method
- **Parameters:** grid
- **Comments:**
  > """
  > Function
  > Converts grid data from a SketchUp attribute dictionary into a standardized hash format,
  > transforming 3D point coordinates from inches to meters and organizing associated result data.
  > Parameters
  > grid : Sketchup::Entity or Sketchup::ComponentInstance
  > A SketchUp entity or instance that contains an attribute dictionary named "grid".
  > This dictionary must include:
  > - "nodes": A 2D array of 3D points (or nil values), where each point has x, y, z attributes.
  > - "is_surface": A boolean indicating whether the grid represents a surface.
  > - "results": An array of numerical values associated with each node.
  > - "valueRange": A two-element array representing the [min, max] range of the results.
  > Returns
  > Hash
  > A hash containing the processed grid data with the following keys:
  > - "is_surface" (Boolean): Indicates if the grid is a surface.
  > - "nodes" (Array of Array of Array of Float or Boolean):
  > A 2D grid where each element is either a 3-element array [x, y, z] in meters (converted from inches via *0.0254),
  > or `false` if the original node was nil.
  > - "values" (Array): The raw result values associated with each node.
  > - "value_range" (Array of Float): The minimum and maximum bounds of the result values.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgrid-method-self-get_initialised_model_dict"></a>`self.get_initialised_model_dict`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Get or initialize the model attribute dictionary for storing grid settings.
  > This method retrieves the 'Grids' attribute dictionary from the active SketchUp model.
  > If the dictionary does not exist, it creates a new one with default values, including
  > initializing the 'grid_id' to 1.
  > Parameters
  > None
  > Returns
  > Hash
  > The attribute dictionary named "Grids" associated with the active model.
  > If the dictionary does not exist, a new one is created and initialized before returning.
  > Create, if necessary, the model attribute dictionary with default settings, current grid ID, etc.

---

#### <a id="moosasgrid-rb-class-custombounds"></a>Class: `CustomBounds`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | entityArray |
| `center` | Instance Method | None |

##### Method Details

###### <a id="moosasgrid-rb-class-custombounds-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** entityArray
- **Comments:**
  > """
  > Function
  > Initializes a bounding box by computing the minimum and maximum coordinates from a collection of entities.
  > Parameters
  > entityArray : Array<Sketchup::Entity>
  > An array of SketchUp entities (e.g., edges or faces) used to compute the spatial bounds. Only entities of type
  > Sketchup::Edge or Sketchup::Face are processed. Each entity must have a `vertices` collection with `position`
  > attributes for coordinate extraction.
  > Returns
  > None
  > This method is a constructor and does not return a value. It initializes instance variables representing
  > the bounding box limits: @maxx, @minx, @maxy, @miny, @maxz, @minz.
  > """

---

###### <a id="moosasgrid-rb-class-custombounds-method-center"></a>`center`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function
  > Calculate and return the center point of a 3D bounding box defined by extreme coordinate values.
  > Parameters
  > None
  > This method does not accept any parameters. It uses instance variables @maxx, @minx, @maxy, @miny, @maxz, and @minz to compute the center.
  > Returns
  > Array<Number>
  > A three-element array representing the (x, y, z) coordinates of the center point, where:
  > - x = (@maxx + @minx) / 2
  > - y = (@maxy + @miny) / 2
  > - z = (@maxz + @minz) / 2

---

#### <a id="moosasgrid-rb-class-moosasgridscalerender"></a>Class: `MoosasGridScaleRender`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | min, max, description, unit, colors, 104, 160), Sketchup::Color.new(249, 236, 80), Sketchup::Color.new(230, 49, 6)], seg_count, decimals |
| `get_color` | Instance Method | data |
| `draw_panel` | Instance Method | references_selection, origin, scale |

##### Method Details

###### <a id="moosasgrid-rb-class-moosasgridscalerender-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** min, max, description, unit, colors, 104, 160), Sketchup::Color.new(249, 236, 80), Sketchup::Color.new(230, 49, 6)], seg_count, decimals
- **Comments:**
  > """
  > Function
  > Initialize a color gradient and value bounds mapping for illuminance visualization.
  > Parameters
  > min : Float
  > The minimum value of the illuminance range.
  > max : Float
  > The maximum value of the illuminance range.
  > description : String, optional
  > Description of the data being represented (default is "Point in time illuminance").
  > unit : String, optional
  > Unit of measurement for the values (default is 'lux').
  > colors : Array of Sketchup::Color, optional
  > Array of SketchUp Color objects defining the gradient spectrum (default is blue, yellow, red).
  > seg_count : Integer, optional
  > Number of segments or steps in the gradient (default is 10).
  > decimals : Integer, optional
  > Number of decimal places to round the bound values (default is 2).
  > Returns
  > None
  > This constructor initializes internal state but does not return a value.
  > Notes
  > - The method generates interpolated colors between the provided color stops.
  > - `seg_count` is incremented by 1 internally to include both endpoints.
  > - Value bounds are linearly distributed between `min` and `max`, rounded to `decimals`.
  > - The description is updated to include the unit information.
  > - Internal attributes `@colors`, `@bounds`, `@unit`, `@description`, and `@seg_count` are set.
  > """
  > colors=colors.map{|c| c.to_a}

---

###### <a id="moosasgrid-rb-class-moosasgridscalerender-method-get_color"></a>`get_color`
- **Type:** Instance Method
- **Parameters:** data
- **Comments:**
  > """
  > Function
  > Interpolates and returns a color based on the input data value by blending between predefined color stops.
  > Parameters
  > data : Numeric
  > The input value used to determine the corresponding color. It is compared against the bounds defined in `@bounds`.
  > Returns
  > Color
  > A color object representing the interpolated color. If `data` is less than the first bound, the first color is returned.
  > If `data` is greater than or equal to the last bound, the last color is returned. Otherwise, the color is linearly blended
  > between the two surrounding colors in `@colors` based on the relative position of `data` within the corresponding bounds.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscalerender-method-draw_panel"></a>`draw_panel`
- **Type:** Instance Method
- **Parameters:** references_selection, origin, scale
- **Comments:**
  > Function
  > Draws a legend panel in the active SketchUp model based on a given selection of references or the entire model bounds.
  > The panel consists of colored segments with labels and a description, positioned according to the spatial dimensions
  > of the input geometry. The orientation and placement of the legend are determined by the smallest and largest axes
  > of the bounding box. The legend is scaled and transformed to fit appropriately within the 3D space.
  > Parameters
  > references_selection : Array<Sketchup::Entity>, optional
  > A collection of SketchUp entities (e.g., faces) used to compute the bounding box for legend positioning.
  > If not provided, the bounding box of the entire active model is used. Default is nil.
  > origin : Geom::Point3d, optional
  > A point that defines the relative offset for placing the legend panel. If not provided, the origin is set to [0,0,0].
  > The final position is calculated relative to the computed anchor point on the bounding box. Default is nil.
  > scale : Float, optional
  > A scaling factor applied to the size of the legend panel. This adjusts the overall dimensions of the drawn elements.
  > Default is 1.0.
  > Returns
  > Sketchup::Group
  > A group object added to the active entities of the model, containing the visual representation of the legend,
  > including colored faces, text labels, and descriptive text. The group is transformed to align with the determined
  > axis directions and scaled appropriately based on the context geometry.

---

#### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver"></a>Class: `MoosasGridScaleSelectionObserver`

| Method | Type | Parameters |
|--------|------|------------|
| `sendScaleScripts` | Instance Method | None |
| `initialize` | Instance Method | None |
| `onSelectionBulkChange` | Instance Method | sel |
| `showScale` | Instance Method | None |
| `showGridStasticsInfo` | Instance Method | None |
| `clearGridStasticsInfo` | Instance Method | None |
| `onSelectionCleared` | Instance Method | sel |
| `colToStr` | Instance Method | col |
| `quote` | Instance Method | str |
| `makeGradient` | Instance Method | grid |
| `populate_script` | Instance Method | grid |
| `closeScale` | Instance Method | None |

##### Method Details

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-sendscalescripts"></a>`sendScaleScripts`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Executes scale-related scripts based on selection consistency and system platform.
  > Determines whether to apply a gradient script based on the uniformity of scale data across selected entities.
  > If all selected entities produce matching scale scripts (excluding the last two characters), a gradient is applied
  > using the first selection. Otherwise, a gray gradient script is executed. Additionally, on macOS (OSX), it blurs
  > the dialog window to prevent UI focus issues.
  > Parameters
  > None
  > This method does not take any parameters. It operates on instance variables and the current selection
  > in the SketchUp model.
  > Returns
  > nil
  > This method returns nil if the scale has not been loaded or should not be shown, based on the
  > `@scaleLoaded` and `@shouldShowScale` instance variables. Otherwise, it performs side effects via
  > script execution in the dialog and returns implicitly nil after completion.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Initializes a new instance of the class, setting up a web dialog for displaying and editing color scales, along with associated callbacks and default state variables.
  > Parameters:
  > None
  > Returns:
  > None

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-onselectionbulkchange"></a>`onSelectionBulkChange`
- **Type:** Instance Method
- **Parameters:** sel
- **Comments:**
  > """
  > Function
  > Handles bulk selection changes by evaluating the selected elements and updating UI components
  > such as scale display and grid statistics information based on the current selection state.
  > Parameters
  > sel : Enumerable
  > A collection of selected elements. It will be converted to an array for processing.
  > Each element is expected to have attribute dictionaries, specifically a "grid" dictionary
  > containing a "results" key.
  > Returns
  > nil
  > This method does not return a meaningful value. It returns nil explicitly in certain cases
  > when the selection does not meet the required conditions (e.g., missing results in grid attributes).
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-showscale"></a>`showScale`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Displays the scale dialog and initializes necessary components for scaling operation.
  > On macOS, it shows the dialog modally; on other platforms, it reinitializes the dialog before showing.
  > It also records the current selection state and triggers the sending of scale-related scripts.
  > Parameters:
  > None
  > Returns:
  > None

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-showgridstasticsinfo"></a>`showGridStasticsInfo`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > showGridStasticsInfo
  > Displays grid statistics information by collecting result data from selected entities' attribute dictionaries.
  > Parameters
  > None
  > This method does not take any parameters. It operates on the current selection in the active SketchUp model.
  > Returns
  > None
  > This method does not return any value. It collects data internally but does not output or return it directly.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-cleargridstasticsinfo"></a>`clearGridStasticsInfo`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > clearGridStasticsInfo
  > Clears grid statistics information. Currently, this method is a placeholder
  > and does not perform any operations. It may be intended to reset or update
  > grid-related statistical data through a dialog interface.
  > Parameters
  > None
  > Returns
  > None
  > """
  > MoosasWebDialog.send("update_sunhour_result",[])

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-onselectioncleared"></a>`onSelectionCleared`
- **Type:** Instance Method
- **Parameters:** sel
- **Comments:**
  > """
  > Function
  > onSelectionCleared
  > Called when the current selection is cleared. Stores the previous selection,
  > closes any active scale, and clears grid statistics information.
  > Parameters
  > sel : object
  > The selection object to be processed. It is expected to have a `to_a` method
  > that converts the selection into an array, which is then stored as the previous selection.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-coltostr"></a>`colToStr`
- **Type:** Instance Method
- **Parameters:** col
- **Comments:**
  > """
  > Function:
  > Converts the RGB components of a color object into a hexadecimal string representation.
  > Parameters:
  > col : object
  > A color object with accessible `red`, `green`, and `blue` attributes, each representing
  > the intensity of the respective color channel as an integer in the range 0-255.
  > Returns:
  > str : string
  > A 6-character uppercase hexadecimal string representing the color in RGB format.
  > Each pair of characters corresponds to the red, green, and blue components,
  > padded with a leading zero if necessary to ensure two digits per channel.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-quote"></a>`quote`
- **Type:** Instance Method
- **Parameters:** str
- **Comments:**
  > Function:
  > Wraps the input string with double quotation marks.
  > Parameters:
  > str : String
  > The input string to be quoted.
  > Returns:
  > String
  > A new string with the original content enclosed in double quotes.

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-makegradient"></a>`makeGradient`
- **Type:** Instance Method
- **Parameters:** grid
- **Comments:**
  > Function:
  > Generates and executes a JavaScript script to create a gradient based on color settings from a grid attribute dictionary.
  > This method is intended for compatibility with legacy code that expects a specific format for color gradient generation.
  > Parameters:
  > grid : object
  > A grid object that contains attribute dictionaries, specifically expected to have a "grid" dictionary with a "type" field.
  > The grid is used to retrieve color configuration and value ranges for gradient generation.
  > Returns:
  > None
  > This method does not return a value. It instead triggers the execution of a JavaScript function within a dialog
  > via `@dialog.execute_script` to render the gradient in a web context.

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-populate_script"></a>`populate_script`
- **Type:** Instance Method
- **Parameters:** grid
- **Comments:**
  > """
  > Function
  > Generates a JavaScript function call string for populating a grid visualization based on color settings and attribute dictionary.
  > Parameters
  > grid : object
  > A grid object that contains an `attribute_dictionaries` hash; specifically expects a sub-hash under the key "grid"
  > containing at least a "type" field used to look up color configuration.
  > Returns
  > str
  > A formatted string representing a JavaScript function call `populate(...)`, which includes:
  > - Number of colors (as integer)
  > - Color values in order: maximum column color, minimum column color, followed by reversed list of other colors
  > - Maximum color value (converted to integer)
  > - Minimum color value (converted to integer)
  > - Index of the color basis mode ("average", "maximum", or "minimum") based on configuration
  > The returned string is ready to be executed or embedded in a JavaScript context.
  > """

---

###### <a id="moosasgrid-rb-class-moosasgridscaleselectionobserver-method-closescale"></a>`closeScale`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Closes the dialog associated with the instance if it is currently visible. Handles cases where the dialog may not be showing by catching exceptions and logging a message.
  > Parameters:
  > None
  > Returns:
  > nil : Returns nil after attempting to close the dialog or handling the exception.

---


---


---

## <a id="moosaslock-rb"></a>MoosasLock.rb

### Classes

#### <a id="moosaslock-rb-class-moosaslock"></a>Class: `MoosasLock`

| Method | Type | Parameters |
|--------|------|------------|
| `self.remain_time` | Class Method | None |
| `self.link_key` | Class Method | None |
| `self.read_key` | Class Method | None |
| `self.close_key` | Class Method | None |
| `self.get_dll_path` | Class Method | None |
| `self.get_key_single_net_flag` | Class Method | None |
| `self.link_flag_is_hard_key` | Class Method | None |
| `self.get_pkpm_registry_key` | Class Method | None |
| `self.get_pkpm_key_name` | Class Method | None |
| `self.get_os_architecture` | Class Method | None |
| `self.check_authorize_code` | Class Method | None |
| `self.check_expire` | Class Method | None |
| `self.remote_validate` | Class Method | None |
| `self.valid` | Class Method | None |

##### Method Details

###### <a id="moosaslock-rb-class-moosaslock-method-self-remain_time"></a>`self.remain_time`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Calculate the remaining time in days between the current date and the expiration date.
  > Parameters:
  > None
  > Returns:
  > int: The difference in days between the expiration date (@exp_date) and the current date.
  > A positive value indicates the number of days until expiration,
  > while a negative value indicates that the expiration date has passed.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-link_key"></a>`self.link_key`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Determines whether the software license key is currently linked or valid based on remaining time.
  > This method checks if the license key remains valid by evaluating the remaining time of the license.
  > If the remaining time is greater than zero, it returns true, indicating the key is still effectively linked.
  > Originally intended to interface with a native DLL to verify hardware key presence, this functionality
  > is currently disabled and replaced with a time-based check.
  > Parameters:
  > None
  > Returns:
  > Boolean :
  > true if the remaining license time is greater than 0 (indicating an active link), false otherwise.
  > In the current implementation, it always returns true when remaining time is positive,
  > simulating a successful license key connection.
  > return true if MoosasConstant::PLUGIN_DEBUG

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-read_key"></a>`self.read_key`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Checks the connection status of the PKPM software license key (hardware dongle) by calling a native DLL function.
  > Displays a warning message if the key is not detected and returns the connection status.
  > Skips the check in debug mode or under specific network and hardware key conditions.
  > Parameters:
  > None
  > Returns:
  > Boolean:
  > true if the software license key is properly connected or if running in debug mode;
  > false if the key is not detected or if execution is skipped due to network/hardware conditions.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-close_key"></a>`self.close_key`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Closes the PKPM license/authorization key by calling a native DLL function.
  > This method conditionally executes only when plugin debugging is disabled.
  > It retrieves the DLL path and invokes the 'CloseKey' function from the native
  > library with no parameters, effectively closing the authorization key used by PKPM.
  > Parameters
  > None
  > Returns
  > nil
  > Returns immediately without action if MoosasConstant::PLUGIN_DEBUG is true;
  > otherwise, returns after calling the native CloseKey function.
  > """

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-get_dll_path"></a>`self.get_dll_path`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Determines and returns the file path to the appropriate DLL based on the system architecture (32-bit or 64-bit).
  > The path is cached in the class variable `@dll_path` to avoid repeated computation.
  > Parameters:
  > None
  > Returns:
  > str: The file system path to the DLL (`pkpmGreenModelFun.dll`) located in either the 32_bit or 64_bit subdirectory,
  > depending on the result of `self.get_os_architecture`. The path is constructed relative to the current file's directory.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-get_key_single_net_flag"></a>`self.get_key_single_net_flag`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Retrieves the single network flag value used for PKPM software configuration.
  > This method first checks if the flag is already set in the instance variable.
  > If not, it attempts to read the 'DestInterrupt=' value from the PKPM.INI configuration file.
  > A default value of 255 is assigned if the flag is uninitialized and no configuration is found.
  > Parameters:
  > None
  > Returns:
  > int: The value of the single network flag, typically read from the 'DestInterrupt=' line
  > in the PKPM.INI file, or 255 if not set or file/config is unavailable.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-link_flag_is_hard_key"></a>`self.link_flag_is_hard_key`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Determines whether the link flag is set as a hard key based on the authorization code.
  > Parameters
  > None
  > This is a class method and does not take any explicit parameters. It relies on the
  > instance variable `@key_auth_code` and may call `get_pkpm_registry_key` to initialize it.
  > Returns
  > bool
  > Returns `False` if `@key_auth_code` is "1", indicating the link flag is not a hard key.
  > Returns `True` otherwise, including when `@key_auth_code` is nil or any value other than "1".
  > """

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-get_pkpm_registry_key"></a>`self.get_pkpm_registry_key`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_pkpm_registry_key
  > Reads PKPM software registry information from the Windows Registry under HKEY_LOCAL_MACHINE.
  > Specifically retrieves the values of 'KeyAuthCode' and 'CFG' from the registry key obtained via `get_pkpm_key_name`.
  > Parameters
  > None
  > This is a class method with no parameters. It internally calls `self.get_pkpm_key_name()` to obtain the registry key path.
  > Returns
  > None
  > This method does not return a value. It sets instance variables `@key_auth_code` and `@key_cfg` with the corresponding registry values.
  > """

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-get_pkpm_key_name"></a>`self.get_pkpm_key_name`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Retrieves the registry key name used to locate the PKPM installation path based on the system architecture.
  > Parameters:
  > None
  > Returns:
  > str: The Windows registry key path as a string. Returns "SOFTWARE\\Wow6432Node\\PKPM\\MAIN\\PATH" for 64-bit systems,
  > and "SOFTWARE\\PKPM\\MAIN\\PATH" for 32-bit systems. The value is cached in the class instance variable @key_name.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-get_os_architecture"></a>`self.get_os_architecture`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Determines and returns the system architecture for Windows platforms based on the RUBY_PLATFORM constant.
  > Parameters:
  > None
  > Returns:
  > str: Returns "x64" if the platform is 64-bit Windows, "x86" if it is 32-bit Windows.
  > Raises a RuntimeError if the operating system is not supported (i.e., not Windows).

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-check_authorize_code"></a>`self.check_authorize_code`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Check the authorization code for the PKPM-MOOSAS software by verifying a SHA1-hashed license key either from a local file or user input.
  > The method first attempts to read an existing authorized code from a local settings file. If not found or invalid, it prompts the user to enter a new authorization code.
  > The entered code is hashed using SHA1 and checked against a predefined list of valid codes (`@authorize_code`). If valid, the hash is saved to the settings file for future use.
  > A hardcoded expiration date (2020-12-31) exists in the system but is not directly enforced within this method.
  > Parameters
  > None
  > This is a class method with no parameters. It relies on class variables (e.g., `@authorize_code`) and file I/O operations.
  > Returns
  > Boolean
  > Returns `true` if the authorization code is valid (either from file or user input), `false` otherwise.
  > Exceptions during file operations or invalid inputs also result in `false`.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-check_expire"></a>`self.check_expire`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Checks whether the current time has exceeded a predefined expiration time.
  > Parameters:
  > None
  > Returns:
  > bool: Returns True if the current time is on or after the expiration time (December 31, 2020, 00:00:00); otherwise, returns False.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-remote_validate"></a>`self.remote_validate`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Perform a remote validation check by sending an HTTP request to a specified URL to determine if the software should be allowed to run based on the server response. If the response indicates a high crash possibility (100 or above), the validation fails.
  > Parameters:
  > None
  > Returns:
  > bool: Returns false if the remote response contains "pkpmvalidate" with a crash possibility greater than or equal to 100.0; otherwise, returns true. Also returns true if an exception occurs during the request or if Sketchup is offline.

---

###### <a id="moosaslock-rb-class-moosaslock-method-self-valid"></a>`self.valid`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Returns the link key associated with the class by invoking the class method `link_key`.
  > Parameters:
  > None
  > Returns:
  > The value returned by the `link_key` class method, which is typically a unique identifier or key used for linking purposes.

---


---


---

## <a id="moosasmap-rb"></a>MoosasMap.rb

### Classes

#### <a id="moosasmap-rb-class-moosasmap"></a>Class: `MoosasMap`

| Method | Type | Parameters |
|--------|------|------------|
| `self.show_ui` | Class Method | None |
| `self.get_long_value` | Class Method | element_id |

##### Method Details

###### <a id="moosasmap-rb-class-moosasmap-method-self-show_ui"></a>`self.show_ui`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Displays the user interface dialog and sets up callback for importing urban building data.
  > The method initializes the dialog with a specific 3D model URL, registers an action callback
  > to handle urban building data import from JSON when triggered, and then displays the dialog
  > either as a modal (on Unix systems) or a standard window depending on the operating system.
  > Parameters
  > None
  > This is a class method with no parameters.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasmap-rb-class-moosasmap-method-self-get_long_value"></a>`self.get_long_value`
- **Type:** Class Method
- **Parameters:** element_id
- **Comments:**
  > """
  > Function
  > Retrieves the long value of a specified element from the dialog.
  > Parameters
  > element_id : int or string
  > The identifier of the element whose value is to be retrieved.
  > Returns
  > int or nil
  > The long value of the specified element, or nil if the element does not exist or has no value.
  > """

---


---


---

## <a id="moosasmeta-rb"></a>MoosasMeta.rb

### Classes

#### <a id="moosasmeta-rb-class-moosasmeta"></a>Class: `MoosasMeta`

| Method | Type | Parameters |
|--------|------|------------|
| `self.get_and_set_dic` | Class Method | dic_name, key_name, data, append |
| `self.reset_saved_data` | Class Method | None |

##### Method Details

###### <a id="moosasmeta-rb-class-moosasmeta-method-self-get_and_set_dic"></a>`self.get_and_set_dic`
- **Type:** Class Method
- **Parameters:** dic_name, key_name, data, append
- **Comments:**
  > """
  > Function
  > get_and_set_dic
  > Retrieves a value from a model's attribute dictionary and optionally appends data to it, then sets the updated value back into the dictionary.
  > Parameters
  > dic_name : String
  > The name of the attribute dictionary.
  > key_name : String
  > The key within the dictionary to retrieve or set.
  > data : Object
  > The data to be stored or appended in the dictionary entry.
  > append : Boolean, optional (default: False)
  > If True, appends the provided data to the existing array value. If False, replaces the existing value with the new data.
  > Returns
  > Object
  > The updated content that was set in the attribute dictionary. If append is True and the original value existed, returns the extended array; otherwise, returns the new data value.
  > """

---

###### <a id="moosasmeta-rb-class-moosasmeta-method-self-reset_saved_data"></a>`self.reset_saved_data`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Resets and sends saved data from the SketchUp model's attributes to the MoosasWebDialog.
  > This includes both the current analysis data and the historical analysis data stored in the model.
  > Parameters:
  > None
  > Returns:
  > None

---


---


---

## <a id="moosasmodel-rb"></a>MoosasModel.rb

### Classes

#### <a id="moosasmodel-rb-class-moosasmodel"></a>Class: `MoosasModel`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | ss, shd |
| `load_weather_data` | Instance Method | None |
| `load_material_data` | Instance Method | None |
| `assign_material` | Instance Method | mat_lib |
| `get` | Instance Method | key |
| `get_total_area` | Instance Method | None |
| `backup` | Instance Method | None |
| `restore` | Instance Method | None |
| `get_all_bounds` | Instance Method | None |
| `get_all_bounds_in_direction` | Instance Method | None |
| `get_all_bounds_info_in_direction` | Instance Method | None |
| `get_all_face` | Instance Method | None |
| `get_all_rad_material` | Instance Method | None |
| `pack_data` | Instance Method | is_detail |
| `print_bounds_points` | Instance Method | None |
| `change_space_parameters` | Instance Method | params |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasmodel-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** ss, shd
- **Comments:**
  > Function:
  > Initializes the object with given spaces and optional shading data, sets up default simulation settings,
  > and loads necessary weather and material data for thermal and energy performance calculations.
  > Parameters:
  > ss : Array or Hash
  > A collection of space objects or definitions to be used in the simulation.
  > shd : Array or nil, optional
  > An optional list of shading elements. If not provided, defaults to an empty array.
  > Returns:
  > None
  > This constructor does not return a value. It initializes instance variables and loads external data.

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-load_weather_data"></a>`load_weather_data`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > load_weather_data
  > Initializes and loads weather data using the MoosasWeather singleton instance,
  > setting up summer/winter day numbers based on current settings.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-load_material_data"></a>`load_material_data`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > load_material_data
  > Loads material data from a CSV file and initializes an array of MoosasMaterial objects.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > None
  > This method does not return any value. It populates the global variable `$rad_lib` with instances of `MoosasMaterial`
  > created from the data in the CSV file. In case of failure, it logs the error and prints an error message.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-assign_material"></a>`assign_material`
- **Type:** Instance Method
- **Parameters:** mat_lib
- **Comments:**
  > """
  > Function
  > Assigns materials from a material library to all faces in the object.
  > Parameters
  > mat_lib : object
  > A material library containing material definitions to be assigned.
  > The exact type depends on the expected format by `Face#assign_material`.
  > Returns
  > nil
  > This method does not return a value. It performs material assignment as a side effect.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get"></a>`get`
- **Type:** Instance Method
- **Parameters:** key
- **Comments:**
  > """
  > Function
  > Retrieve the value associated with the specified key from the settings hash.
  > Parameters
  > key : object
  > The key whose associated value is to be retrieved from the internal settings hash.
  > Returns
  > object
  > The value associated with the given key in the settings hash. Returns `nil` if the key is not present.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_total_area"></a>`get_total_area`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_total_area
  > Calculates and returns the total area of all spaces in the building. The value is cached
  > in the instance variable @total_area to avoid recalculation on subsequent calls.
  > Parameters
  > None
  > Returns
  > Float or Integer
  > The total area of all spaces (in square meters). Returns the cached value if already computed.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-backup"></a>`backup`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Creates a backup of the current settings and propagates the backup operation to all associated spaces.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-restore"></a>`restore`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > restore : None
  > Restores the current instance's settings and spaces to their previous backup states.
  > Parameters
  > None
  > This method does not accept any arguments.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_all_bounds"></a>`get_all_bounds`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_all_bounds
  > Retrieves the combined bounds from all spaces in the instance.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > list of bounds
  > A list containing all bounds from each space in the `@spaces` collection.
  > The bounds from individual spaces are concatenated into a single flat list.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_all_bounds_in_direction"></a>`get_all_bounds_in_direction`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Organizes all boundary objects into groups based on their orientation/direction.
  > Parameters
  > None
  > Returns
  > Array of Arrays
  > A 4-element array where each subarray contains boundary objects oriented in a specific direction:
  > - bounds_in_dir[0]: boundaries facing South
  > - bounds_in_dir[1]: boundaries facing West
  > - bounds_in_dir[2]: boundaries facing North
  > - bounds_in_dir[3]: boundaries facing East
  > Each boundary's direction index is obtained via its `get_orientation()` method.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_all_bounds_info_in_direction"></a>`get_all_bounds_info_in_direction`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieve window-to-wall ratio and settings for all boundary surfaces in each directional group.
  > Parameters
  > None
  > Returns
  > list of lists of lists
  > A nested list structure containing window-to-wall ratios and settings for each boundary surface.
  > The outer list corresponds to directional groups; the middle list corresponds to boundary surfaces
  > within a direction; the inner list contains two elements: [wwr (float), settings (dict/object)].
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_all_face"></a>`get_all_face`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieve all unique faces from spaces and shading elements.
  > Parameters
  > None
  > Returns
  > Array
  > An array of unique face objects (without duplicates) collected from all spaces
  > and shading elements. Each face is represented as an object with an `id` attribute
  > used to ensure uniqueness in the internal hash map.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-get_all_rad_material"></a>`get_all_rad_material`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieve all radiation materials from faces in the model.
  > This method collects all faces using `get_all_face`, ensures each face has a material assigned
  > (by assigning one from the global radiation library if missing), and counts the occurrence
  > of each material across all faces.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > Hash
  > A hash where keys are material objects (or names) and values are integers representing
  > the number of faces that use each material. If a face had no material, it is assigned
  > one from the global `$rad_lib` before counting.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-pack_data"></a>`pack_data`
- **Type:** Instance Method
- **Parameters:** is_detail
- **Comments:**
  > """
  > Function
  > Packs space-related data into a structured hash, optionally including detailed information.
  > Parameters
  > is_detail : bool, optional
  > If true, includes detailed data in each space's packed result. Defaults to False.
  > Returns
  > Hash
  > A hash containing:
  > - "spaces" : Array of packed space data (Hash objects), each representing individual space details.
  > - "area" : Total floor area of all spaces, calculated via `get_total_area()`.
  > - "height" : Maximum building height in meters, derived from the highest space (including floor thickness converted from inches to meters).
  > - "floor_height" : Average floor-to-floor height across all spaces in meters.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-print_bounds_points"></a>`print_bounds_points`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Prints the bounds information for all spaces in the current context.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > nil
  > This method does not return a value (implicitly returns nil).
  > """

---

###### <a id="moosasmodel-rb-class-moosasmodel-method-change_space_parameters"></a>`change_space_parameters`
- **Type:** Instance Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Updates a specific attribute of the settings for a space identified by its ID within the @spaces collection.
  > Parameters:
  > params : Array
  > An array containing three elements:
  > - space_id (Any): The unique identifier of the space to be modified.
  > - attribute (Symbol or String): The name of the setting attribute to update.
  > - space_data (Any): The new value to assign to the specified attribute.
  > Returns:
  > None
  > This method does not return any value. It modifies the settings of the target space in place.

---

#### <a id="moosasmodel-rb-class-moosasgeometry"></a>Class: `MoosasGeometry`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | f, t, i |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasgeometry-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** f, t, i
- **Comments:**
  > Function:
  > Initializes a new instance of the class with face, transformation, and ID attributes.
  > Parameters:
  > f : object
  > The face object associated with the instance.
  > t : object
  > The transformation data applied to the face.
  > i : int or str
  > A unique identifier for the instance.
  > Returns:
  > None
  > This constructor does not return a value.

---

#### <a id="moosasmodel-rb-class-moosasmaterial"></a>Class: `MoosasMaterial`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | params |
| `self.search_material` | Class Method | name_str, mat_lib |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasmaterial-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** params
- **Comments:**
  > """
  > Function
  > Initializes a new instance of the class with material and category data.
  > Parameters
  > params : Array
  > An array containing material properties in the following order:
  > - params[0] : String, the category of the material.
  > - params[1] : String, the name of the material.
  > - params[2] : String, the type of the material.
  > - params[3] : Numeric or String, the red component (R) of the color.
  > - params[4] : Numeric or String, the green component (G) of the color.
  > - params[5] : Numeric or String, the blue component (B) of the color.
  > - params[6] : Numeric or String, the specular value (spec) of the material.
  > - params[7] : Numeric or String, the roughness value (rough) of the material.
  > Returns
  > None
  > This constructor does not return a value. It initializes object attributes.
  > """

---

###### <a id="moosasmodel-rb-class-moosasmaterial-method-self-search_material"></a>`self.search_material`
- **Type:** Class Method
- **Parameters:** name_str, mat_lib
- **Comments:**
  > Function
  > Search for a material index in the material library based on a given name string and material category mapping.
  > This method attempts to identify a material by matching a provided name string against predefined categories
  > and material names within a material library. It first determines the appropriate category by scanning the
  > input string against known categories (case-insensitive), then searches within that category for a matching
  > material name. If a material has a placeholder name "-", it may be selected as a default.
  > Parameters
  > name_str : str
  > Input string representing the material name or description. Spaces are replaced with underscores before processing.
  > mat_lib : list of MoosasMaterial objects
  > The material library containing material entries with attributes such as `name`, `category`.
  > Returns
  > idx : int or nil
  > Index of the matched material in the material library. Returns `nil` if no match is found.
  > 转义为标准category,忽略大小写

---

#### <a id="moosasmodel-rb-class-moosasspace"></a>Class: `MoosasSpace`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | f, h, c, b, id |
| `calculate_zone_radation` | Instance Method | model |
| `apply_settings` | Instance Method | setting_key |
| `visualize_orientation` | Instance Method | entities |
| `get_weight_center` | Instance Method | None |
| `construct_space_volume` | Instance Method | entities |
| `get_quick_location` | Instance Method | None |
| `assign_type_directly` | Instance Method | groundHeight |
| `get_all_face` | Instance Method | None |
| `backup` | Instance Method | None |
| `restore` | Instance Method | None |
| `pack_data` | Instance Method | is_detail |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasspace-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** f, h, c, b, id
- **Comments:**
  > Function:
  > Initializes a new instance of the class with floor, height, ceiling, and boundary data, computes derived properties such as total area and height in meters, assigns a unique identifier if not provided, sets up default zone settings, and applies standard-based configurations based on user interface settings.
  > Parameters:
  > f : Array<Floor>
  > An array of floor objects representing multifloor layout; used to compute total floor area.
  > h : Numeric
  > The height of the space in inches; converted to meters using a constant multiplier.
  > c : Array<Ceiling>
  > An array of ceiling objects associated with the floors.
  > b : Array<Edge>
  > An array of boundary edges defining the perimeter of the space; used for ID generation and spatial calculations.
  > id : String, optional
  > A unique identifier for the space. If not provided, it is automatically generated based on area, height, boundary count, WWR values, and centroid coordinates.
  > Returns:
  > None
  > This method initializes the object's state and does not return a value.

---

###### <a id="moosasmodel-rb-class-moosasspace-method-calculate_zone_radation"></a>`calculate_zone_radation`
- **Type:** Instance Method
- **Parameters:** model
- **Comments:**
  > """
  > Function
  > calculate_zone_radation
  > Calculates and aggregates summer and winter solar radiation values for all boundaries
  > within a zone based on the provided model geometry. The method updates the instance's
  > settings with total zone-level radiation values, rounded to two decimal places.
  > Parameters
  > model : Object
  > A SketchUp model or equivalent structure passed as an argument, though it is
  > immediately reassigned inside the method. The actual model data used comes from
  > the result of `self.get_all_face`, which is expected to return an array of face
  > objects containing geometric data for radiation analysis.
  > Returns
  > None
  > This method does not return a value. It modifies the `@settings` hash in place by
  > setting the following keys:
  > - "zone_summerrad": Total summer radiation across all boundaries, rounded to 2 decimals.
  > - "zone_winterrad": Total winter radiation across all boundaries, rounded to 2 decimals.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-apply_settings"></a>`apply_settings`
- **Type:** Instance Method
- **Parameters:** setting_key
- **Comments:**
  > """
  > Function
  > Apply settings from a specified setting key to the current configuration.
  > This method loads a dictionary of settings based on the provided key from a global template (`$template`).
  > It initializes the `zone_standard` in the instance settings if not already set. Then, for each key in the
  > loaded setting dictionary, it sets the value in the instance's `@settings` if the key does not exist, or
  > if its current value matches the corresponding value from the previous `zone_standard`. Finally, it updates
  > the `zone_standard` to the new setting key.
  > Parameters
  > setting_key : String
  > The key used to look up the setting dictionary in the global `$template` hash. This determines which
  > set of default settings will be applied.
  > Returns
  > nil
  > This method does not return a value. It modifies the `@settings` instance variable in place.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-visualize_orientation"></a>`visualize_orientation`
- **Type:** Instance Method
- **Parameters:** entities
- **Comments:**
  > Function:
  > Visualizes the orientation of entities within specified bounds by applying a visualization factor to each bound.
  > Parameters:
  > entities : object
  > The entities to be visualized. The exact type depends on the context in which the method is used, typically representing graphical or geometric data.
  > Returns:
  > object
  > The modified entities after applying the visualization factor for each bound in @bounds.

---

###### <a id="moosasmodel-rb-class-moosasspace-method-get_weight_center"></a>`get_weight_center`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Calculate the average weight center across all floor elements.
  > This method computes the weight center for each floor element, aggregates
  > their coordinates, and returns the averaged center point in 3D space.
  > Parameters
  > None
  > This method does not accept any parameters. It operates on the instance
  > variable `@floor`, which is expected to be an array of objects that
  > respond to the `get_weight_center` method.
  > Returns
  > Array<Float>
  > A three-element array representing the [x, y, z] coordinates of the
  > averaged weight center. Each coordinate is the mean of the corresponding
  > coordinates from all floor elements' weight centers.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-construct_space_volume"></a>`construct_space_volume`
- **Type:** Instance Method
- **Parameters:** entities
- **Comments:**
  > """
  > Function
  > Constructs a 3D volume representing a space by creating a face from floor outline vertices and extruding it vertically.
  > This method extracts the outer loop vertices of the first floor face, raises them vertically by 10,000 units
  > to form a horizontal face, ensures the face normal points upward in the Z direction, and then extrudes
  > (push/pull) the face by the specified height to create a solid volume. The modified entities collection is returned.
  > Parameters
  > entities : Sketchup::Entities
  > The entities collection to which the new face and volume will be added.
  > Typically part of a SketchUp model's drawing context.
  > Returns
  > Sketchup::Entities
  > The same entities collection after attempting to add the constructed face and extruded volume.
  > If an error occurs during construction, the original entities collection is returned unmodified.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-get_quick_location"></a>`get_quick_location`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Calculate the average 3D position (centroid) of all vertices from the outer loops of faces in the floor.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > Array[Float]
  > A three-element array representing the averaged x, y, and z coordinates
  > of all vertices across all outer loops of the faces in @floor.
  > The values are computed by summing each coordinate component and dividing
  > by the total number of vertices.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-assign_type_directly"></a>`assign_type_directly`
- **Type:** Instance Method
- **Parameters:** groundHeight
- **Comments:**
  > """
  > Function
  > assign_type_directly
  > Assigns entity types directly to floor, ceiling, wall, glazing, and shading components based on the given ground height
  > and material properties. This method categorizes building elements such as floors, walls, and glazings into appropriate
  > semantic types (e.g., ground floor, roof, internal/external walls) for further processing or analysis.
  > Parameters
  > groundHeight : Float
  > The reference height used to determine which floor elements should be classified as ground floor.
  > Any floor with height less than or equal to `groundHeight + 1.0` will be marked as a ground floor.
  > Returns
  > nil
  > Returns nil if any of the required instance variables (`@floor`, `@ceils`, `@bounds`) are not initialized.
  > Otherwise, performs in-place type assignment and returns nothing (nil implicitly).
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-get_all_face"></a>`get_all_face`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_all_face
  > Returns a flattened list of all face elements including floors, ceilings, walls, internal walls,
  > and their associated glazing and shading components from the current object's collections.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > Array
  > A flattened array containing all face objects (MoosasFaces) from @floor, @ceils, @bounds.walls,
  > and @internal_wall, along with their respective glazings and shading sub-elements.
  > """
  > return as MoosasFaces

---

###### <a id="moosasmodel-rb-class-moosasspace-method-backup"></a>`backup`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Creates a backup of the current object's settings and all associated floor, ceiling,
  > and boundary objects by cloning the settings and invoking the backup method on each component.
  > Parameters
  > None
  > Returns
  > nil
  > Always returns nil after completing the backup process.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-restore"></a>`restore`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Restores the object's state to a previously saved configuration by resetting settings and recursively restoring all associated floor, ceiling, and boundary components.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > nil
  > This method always returns nil upon completion.
  > """

---

###### <a id="moosasmodel-rb-class-moosasspace-method-pack_data"></a>`pack_data`
- **Type:** Instance Method
- **Parameters:** is_detail
- **Comments:**
  > Function:
  > Packs the data of the current object and its associated face data into a structured format.
  > The method collects information about the object's settings and recursively gathers packed
  > data from all faces returned by `get_all_face`. The resulting structure includes both
  > metadata (such as ID and settings) and an array of packed face data.
  > Parameters:
  > is_detail : bool
  > A flag indicating whether detailed data should be included in the packing process.
  > If true, more comprehensive information is included for each face; otherwise, only basic data is packed.
  > Returns:
  > Array
  > A two-element array where the first element is a hash containing the object's ID and settings,
  > and the second element is an array of packed face data obtained by calling `pack_data(is_detail)`
  > on each face returned by `get_all_face`.

---

#### <a id="moosasmodel-rb-class-moosasedge"></a>Class: `MoosasEdge`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | e, height, require_infer |
| `calculate_radiation` | Instance Method | model |
| `visualize_factor` | Instance Method | entities |
| `set_len` | Instance Method | length |
| `assign_value_directly` | Instance Method | wwr, normal, len_m, height_m |
| `infer_type` | Instance Method | None |
| `set_edge_center_point` | Instance Method | floor_height |
| `set_edge_normal` | Instance Method | None |
| `reverse_normal` | Instance Method | None |
| `get_length` | Instance Method | None |
| `get_length_in_m` | Instance Method | None |
| `get_vface_ids` | Instance Method | None |
| `backup` | Instance Method | None |
| `restore` | Instance Method | None |
| `get_orientation` | Instance Method | None |
| `get_edge_point_in_meter` | Instance Method | None |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasedge-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** e, height, require_infer
- **Comments:**
  > """
  > Function
  > Initialize a new instance of the class with edge, height, and optional inference settings.
  > Parameters
  > e : Edge
  > The edge object associated with this instance, representing the geometric edge.
  > height : float
  > The height of the edge in inches. Used to compute area and set spatial properties.
  > require_infer : bool, optional, default=True
  > If True, performs additional initialization tasks such as calculating area and setting center point.
  > If False, skips these computations.
  > Returns
  > None
  > This constructor does not return a value. It initializes instance variables and sets up default settings.
  > Notes
  > - The area in square meters is calculated using the length of the edge, given height, and inch-to-meter squared multiplier.
  > - The center point of the edge is computed if `require_infer` is True.
  > - Default thermal and optical settings are initialized for opaque and glazing components, including U-values, SHGC, and visible transmittance.
  > - Radiation values for summer and winter are initialized to zero.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-calculate_radiation"></a>`calculate_radiation`
- **Type:** Instance Method
- **Parameters:** model
- **Comments:**
  > Function:
  > Calculate the total solar radiation for summer and winter periods on glazing elements in a model, weighted by their area. The method computes radiation using cumulative sky data and updates the settings hash with aggregated radiant values.
  > Parameters:
  > model : object
  > A representation of the building or geometric model used in radiation calculation. This is passed to the radiance calculation function to determine visible geometry from each glazing element's perspective.
  > Returns:
  > None
  > The method modifies the instance variable @settings in place, setting the keys 'summer_rad' and 'winter_rad' to the total weighted radiation values (in W·h/m² or similar unit) across all glazing elements. No value is returned.

---

###### <a id="moosasmodel-rb-class-moosasedge-method-visualize_factor"></a>`visualize_factor`
- **Type:** Instance Method
- **Parameters:** entities
- **Comments:**
  > """
  > Function
  > Visualizes a geometric factor by creating a face entity in 3D space based on the wall center and normal vector.
  > This method computes an origin point from the first wall's weight center and uses the normal vector (scaled)
  > to define the orientation and position of a quadrilateral face. The face is added to the given entities
  > collection, effectively visualizing a directional or structural indicator.
  > Parameters
  > entities : Sketchup::Entities
  > The entities collection to which the generated face will be added.
  > Must be a valid SketchUp entities container (e.g., from a group or component).
  > Returns
  > Sketchup::Entities
  > The same entities collection with the new face added.
  > Returns the modified entities object to allow for method chaining.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-set_len"></a>`set_len`
- **Type:** Instance Method
- **Parameters:** length
- **Comments:**
  > """
  > Function
  > Sets the length attribute of the instance to the specified value.
  > Parameters
  > length : int or float
  > The value to be assigned to the instance variable `@len`.
  > Returns
  > None
  > This method does not return any value.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-assign_value_directly"></a>`assign_value_directly`
- **Type:** Instance Method
- **Parameters:** wwr, normal, len_m, height_m
- **Comments:**
  > """
  > Function
  > assign_value_directly : Assigns values directly to instance variables for wall-related properties.
  > Parameters
  > wwr : float
  > Window-to-wall ratio, representing the proportion of window area relative to the wall area.
  > normal : Array<Numeric>
  > Normal vector of the wall surface, typically in the form [x, y, z], indicating orientation.
  > len_m : float
  > Length of the wall in meters.
  > height_m : float
  > Height of the wall in meters.
  > Returns
  > None
  > This method does not return a value; it initializes or updates instance variables.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-infer_type"></a>`infer_type`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > infer_type
  > Determines if the edge is an internal edge by checking whether any wall or glazing associated with the edge
  > is of an internal type. If an internal wall or glazing is found, sets `@is_internal_edge` to true and returns early.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > nil or terminates early
  > The method does not explicitly return a value (returns nil implicitly), but may terminate early upon finding
  > an internal wall or glazing. Its primary effect is setting the instance variable `@is_internal_edge`.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-set_edge_center_point"></a>`set_edge_center_point`
- **Type:** Instance Method
- **Parameters:** floor_height
- **Comments:**
  > """
  > Function
  > set_edge_center_point :
  > Calculates and sets the center point of an edge in 3D space, with the z-coordinate adjusted by a given floor height.
  > Parameters
  > floor_height : Numeric
  > The height value used to adjust the z-coordinate of the center point, typically representing the elevation of the floor.
  > Returns
  > None
  > This method does not return a value. It modifies the instance variable `@cp` to store the computed center point as a 3-element array [cx, cy, cz].
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-set_edge_normal"></a>`set_edge_normal`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function
  > Set the normal vector of an edge based on its direction and length.
  > The method computes the normalized direction vector of the edge defined by two points,
  > then calculates the perpendicular (normal) vector in 2D plane, assuming the edge lies in the XY-plane.
  > The resulting normal vector is stored as a 3D vector with z-component set to zero.
  > Parameters
  > None
  > Returns
  > None
  > The method modifies the instance variable `@normal` in place,
  > setting it to the computed normal vector as an array [nx, ny, nz].

---

###### <a id="moosasmodel-rb-class-moosasedge-method-reverse_normal"></a>`reverse_normal`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Reverse the direction of the normal vector.
  > This method inverts the x and y components of the instance's normal vector
  > while keeping the z component unchanged, effectively reversing its direction
  > in the xy-plane.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > Array<Number>
  > The modified normal vector with the x and y components negated and
  > the z component preserved. The result is assigned back to the instance
  > variable `@normal` and returned implicitly.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-get_length"></a>`get_length`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Calculate and return the length of the edge.
  > This method computes the Euclidean distance between two points stored in the `@edge` array
  > if `@len` is not already set. The result is cached in the instance variable `@len` to avoid
  > redundant calculations in subsequent calls.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > Float
  > The length of the edge as a floating-point number, representing the Euclidean distance
  > between the two endpoints of the edge.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-get_length_in_m"></a>`get_length_in_m`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_length_in_m : float
  > Converts and returns the length in meters. If the length in meters (@len_m) is already calculated and stored,
  > it returns the cached value. Otherwise, it calculates the length by multiplying the result of `get_length()`
  > (assumed to be in inches) with the inch-to-meter conversion multiplier from MoosasConstant, caches it, and returns it.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > float
  > The length in meters. The value is cached in the instance variable @len_m for subsequent calls.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-get_vface_ids"></a>`get_vface_ids`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_vface_ids
  > Retrieve the entity IDs of all face objects associated with walls and glazings.
  > Parameters
  > None
  > Returns
  > Array<Integer>
  > A list of entity IDs from the face objects of walls and glazings stored in the instance variables @walls and @glazings.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-backup"></a>`backup`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function:
  > Creates a backup of the current state of the object's properties, including wall and glazing settings,
  > by storing copies of mutable attributes to allow for later restoration.
  > Parameters:
  > None
  > Returns:
  > None
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-restore"></a>`restore`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Restores the object's state to its backup values by resetting instance variables
  > and recursively calling restore on associated wall and glazing objects.
  > Parameters:
  > None
  > Returns:
  > None
  > Notes:
  > This method resets @wwr to the backup value @b_wwr, sets @settings to nil and then
  > restores it from the backup @b_settings. It also invokes the restore method on each
  > element in the @walls and @glazings collections, propagating the restoration process
  > to associated objects.

---

###### <a id="moosasmodel-rb-class-moosasedge-method-get_orientation"></a>`get_orientation`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Get the orientation based on the normal vector.
  > Determines the cardinal direction (east, west, north, or south) corresponding to the
  > object's normal vector by computing the cosine of the angle with the x-axis and comparing
  > against predefined angular thresholds. The result is cached in the instance variable `@ori`
  > to avoid recomputation on subsequent calls.
  > Parameters
  > None
  > Returns
  > Symbol
  > A symbol representing the orientation, one of:
  > - MoosasConstant::ORIENTATION_EAST
  > - MoosasConstant::ORIENTATION_WEST
  > - MoosasConstant::ORIENTATION_NORTH
  > - MoosasConstant::ORIENTATION_SOUTH
  > The orientation is determined based on the direction of the normal vector.
  > """

---

###### <a id="moosasmodel-rb-class-moosasedge-method-get_edge_point_in_meter"></a>`get_edge_point_in_meter`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function
  > Retrieves the coordinates of the two end points of an edge, converted to meters.
  > Parameters
  > None
  > This method does not take any parameters. It operates on the instance's `edge` attribute,
  > which is expected to be a collection of two vertices with `x`, `y`, and `z` coordinate attributes.
  > Returns
  > Array[Array[Float, Float, Float], Array[Float, Float, Float]]
  > A nested array containing two 3D points in meters:
  > - The first inner array represents the (x, y, z) coordinates of the first vertex.
  > - The second inner array represents the (x, y, z) coordinates of the second vertex.
  > Coordinates are converted to meters using the `to_m` method assumed to be available on coordinate values.

---

#### <a id="moosasmodel-rb-class-moosasface"></a>Class: `MoosasFace`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | face, transformation, area, nor, id, uid |
| `assign_material` | Instance Method | mat_lib |
| `calculate_height` | Instance Method | None |
| `get_transformation_vs` | Instance Method | None |
| `get_transformation_vs_3d` | Instance Method | None |
| `centroid` | Instance Method | None |
| `get_height_info` | Instance Method | None |
| `get_triangle_area` | Instance Method | p1, p2, p3 |
| `get_transformation_mesh_polygons` | Instance Method | None |
| `get_edges` | Instance Method | None |
| `get_bottom_edge` | Instance Method | None |
| `is_glazing` | Instance Method | None |
| `backup` | Instance Method | None |
| `restore` | Instance Method | None |
| `pack_data` | Instance Method | is_detail |

##### Method Details

###### <a id="moosasmodel-rb-class-moosasface-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** face, transformation, area, nor, id, uid
- **Comments:**
  > Function:
  > Initializes a new instance of the class with given geometric and physical properties,
  > calculates derived attributes such as height if applicable, and sets default values
  > for optional attributes including material, glazing, shading, and thermal settings.
  > Parameters:
  > face : Geometric entity representing the surface (e.g., a face in a 3D model)
  > The primary geometry associated with the object; used to derive additional properties.
  > transformation : Transformation matrix or object
  > Defines spatial placement and orientation of the face in 3D space.
  > area : Float
  > Surface area of the face in square inches.
  > nor : Vector or Array, optional, default: nil
  > Normal vector of the face; if not provided, it may be computed from the face.
  > id : String or Integer, optional, default: nil
  > Identifier for the object; used for referencing in larger models.
  > uid : String or Integer, optional, default: nil
  > Unique identifier for the instance; ensures uniqueness across the system.
  > Returns:
  > None
  > This method is a constructor and does not return a value. It initializes the object's state.

---

###### <a id="moosasmodel-rb-class-moosasface-method-assign_material"></a>`assign_material`
- **Type:** Instance Method
- **Parameters:** mat_lib
- **Comments:**
  > Function:
  > Assigns a material to the current object based on its existing material name or type, using a given material library.
  > The method first attempts to match the material by its original name and then by display name. If no match is found,
  > it assigns a default material based on the object's type (e.g., floor, wall, window, roof).
  > Parameters:
  > mat_lib : Hash or Array
  > A collection representing the available materials, used as input for searching and matching by name.
  > Returns:
  > None
  > This method does not return a value. It sets the instance variable `@material` to the matched material number
  > (as determined by `MoosasMaterial.search_material`) or leaves it as nil if no match is found.

---

###### <a id="moosasmodel-rb-class-moosasface-method-calculate_height"></a>`calculate_height`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Calculate the average height (z-coordinate) of the transformed vertices of a face.
  > Parameters
  > self : object
  > The instance of the class containing this method. It is expected to have
  > the following attributes:
  > - @height (Float): Instance variable to store the computed average height.
  > - @face (Object): An object representing a geometric face, which contains
  > a collection of vertices.
  > - @face.vertices (Array): A list of vertex objects, each having a `position`
  > attribute representing its 3D coordinates.
  > - transformation (Geom::Transformation or similar): A transformation matrix
  > applied to each vertex position.
  > Returns
  > None
  > This method modifies the instance variable @height in place, setting it to
  > the average z-coordinate of the transformed vertex positions.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_transformation_vs"></a>`get_transformation_vs`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_transformation_vs
  > Computes and returns the transformed 2D coordinates of the face's vertices
  > by applying the current transformation matrix to each vertex position.
  > The result is cached to avoid redundant computation on subsequent calls.
  > Parameters
  > None
  > This method does not accept any parameters. It operates on instance variables:
  > - @vs: cache for transformed vertex coordinates
  > - @face: contains the vertices to be transformed
  > - @transformation: a transformation matrix applied to each vertex position
  > Returns
  > Array[Array[Numeric, Numeric]]
  > An array of 2-element arrays representing the x and y coordinates
  > of each transformed vertex in 2D space. Each inner array corresponds
  > to one vertex in the format [x, y].
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_transformation_vs_3d"></a>`get_transformation_vs_3d`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Computes and returns the 3D transformed vertex positions after applying a transformation matrix and unit conversion.
  > The method iterates over each vertex of the face, applies a transformation (typically a matrix transformation),
  > and converts the resulting coordinates from inches to meters (using factor 0.0254). The transformed 3D points
  > are stored in the instance variable `@vs_3d` and returned as an array.
  > Parameters
  > None
  > This method does not take any parameters. It operates on the instance variables:
  > - `@face`: An object with a `vertices` collection.
  > - `@transformation`: A transformation matrix (e.g., from SketchUp's Geom::Transformation) applied to each vertex.
  > - `@vs_3d`: Will be initialized as an empty array to store the resulting 3D points.
  > Returns
  > Array<Array<Float>>
  > An array of 3-element arrays representing 3D points in meters.
  > Each sub-array contains [x, y, z] coordinates after transformation and unit conversion.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-centroid"></a>`centroid`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Calculates the centroid of a face by transforming the positions of its vertices
  > and computing the average coordinates in 3D space.
  > Parameters:
  > None
  > Returns:
  > Geom::Point3d : A 3D point representing the centroid of the transformed face vertices.

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_height_info"></a>`get_height_info`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Extracts height information from transformed vertex positions of the face.
  > This method computes the z-coordinates (heights) of all vertices of the face
  > after applying a transformation matrix, then returns the minimum height,
  > the reference height (@height), and the maximum height among the transformed vertices.
  > Parameters
  > None
  > Returns
  > Array[Float, Float, Float]
  > An array containing three elements:
  > - The minimum z-coordinate (minimum height) among all transformed vertices.
  > - The reference height stored in the instance variable @height.
  > - The maximum z-coordinate (maximum height) among all transformed vertices.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_triangle_area"></a>`get_triangle_area`
- **Type:** Instance Method
- **Parameters:** p1, p2, p3
- **Comments:**
  > """
  > Function
  > Calculate the area of a triangle given three points in 2D space using Heron's formula.
  > Parameters
  > p1 : Point
  > The first vertex of the triangle. Must have a `distance` method to compute Euclidean distance to another point.
  > p2 : Point
  > The second vertex of the triangle. Must have a `distance` method to compute Euclidean distance to another point.
  > p3 : Point
  > The third vertex of the triangle. Must have a `distance` method to compute Euclidean distance to another point.
  > Returns
  > Float
  > The area of the triangle formed by points p1, p2, and p3. Returns a non-negative float value representing the area.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_transformation_mesh_polygons"></a>`get_transformation_mesh_polygons`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieves the transformed 2D polygon representation of a face's mesh after applying a geometric transformation.
  > This method extracts the polygons from the underlying mesh of a face, applies a transformation matrix to each vertex of every triangle, and returns the resulting 2D coordinates in an array format suitable for 2D rendering or geometric processing.
  > Parameters
  > None
  > Returns
  > Array<Array<Array<Float>>>
  > A nested array structure representing the list of transformed triangular polygons.
  > Each polygon is represented as a triangle with three vertices, and each vertex is an array of two Float values [x, y] in 2D space.
  > The structure follows: [[[x1, y1], [x2, y2], [x3, y3]], ...] for all triangles in the mesh.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_edges"></a>`get_edges`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Computes and returns the transformed edge coordinates of the face.
  > This method iterates over each edge in the associated face, applies a transformation
  > to the start and end positions of the edge, and stores the resulting transformed
  > coordinate pairs.
  > Parameters
  > None
  > This method does not take any parameters. It operates on instance variables:
  > - @face: An object that contains a collection of edges.
  > - @transformation: A transformation matrix or operator applied to edge endpoints.
  > Returns
  > Array<Array<Vector>>
  > An array of arrays, where each inner array contains two transformed points
  > (start and end positions) representing an edge. Each point is typically a Vector
  > or coordinate-like object resulting from the transformation.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-get_bottom_edge"></a>`get_bottom_edge`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Returns the edge with the minimum combined z-coordinate value from a collection of edges.
  > This method caches the result in the instance variable `@be` to avoid recomputation in subsequent calls.
  > If `@be` is already set, it is returned immediately. Otherwise, the method computes the bottom edge by
  > evaluating the sum of z-coordinates of both endpoints of each edge and selecting the edge with the smallest sum.
  > Parameters
  > None
  > Returns
  > Array(Endpoint, Endpoint) or nil
  > The edge (represented as an array of two endpoints) with the smallest combined z-coordinate.
  > Each endpoint is expected to have a `z` attribute. Returns nil if no edges are available.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-is_glazing"></a>`is_glazing`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > is_glazing
  > Determines whether the current face is considered glazing based on material transparency.
  > If the material's alpha value is below a specified threshold, it configures glazing settings
  > and returns true; otherwise, returns false.
  > Parameters
  > self : object
  > The instance of the class containing this method, assumed to have `@face` and `@settings` attributes.
  > - @face: An object with a `material` attribute representing the surface material.
  > - @settings: A hash that will be updated with glazing thermal properties if the material is transparent.
  > Attributes (used internally)
  > @face.material : object or nil
  > The material applied to the face. Must respond to `alpha`. Can be nil.
  > @face.material.alpha : float
  > The alpha (transparency) value of the material, expected to be in the range [0.0, 1.0].
  > MoosasConstant::MATERIAL_ALPHA_THRESHOLD : float
  > Class constant defining the alpha threshold below which a material is treated as glazing.
  > MoosasConstant::WIN_U : float
  > Class constant representing the U-value assigned to glazing surfaces.
  > MoosasConstant::WIN_SHGC : float
  > Class constant representing the Solar Heat Gain Coefficient (SHGC) assigned to glazing surfaces.
  > @settings["u"] : float
  > Updated with MoosasConstant::WIN_U if the material is glazing.
  > @settings["s"] : float
  > Updated with MoosasConstant::WIN_SHGC if the material is glazing.
  > Returns
  > Boolean
  > true if the material exists and its alpha value is below the threshold (indicating glazing);
  > false otherwise.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-backup"></a>`backup`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Creates a backup copy of the current settings by cloning the `@settings` instance variable
  > and assigning it to the `@b_settings` instance variable.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > Object
  > The return value is the result of the `clone` operation, which is the duplicated object
  > assigned to `@b_settings`. While the method does not explicitly return a value,
  > Ruby methods return the result of the last expression, which in this case is the cloned object.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-restore"></a>`restore`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Restores the current settings to a previously stored backup state.
  > This method resets the `@settings` instance variable to `nil` and then
  > reassigns it with the value stored in the backup instance variable `@b_settings`,
  > effectively reverting any changes made to the settings.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > Object
  > The value of `@b_settings` assigned to `@settings`, typically a settings object or hash.
  > The return is implicit, as the last evaluated expression is the assignment.
  > """

---

###### <a id="moosasmodel-rb-class-moosasface-method-pack_data"></a>`pack_data`
- **Type:** Instance Method
- **Parameters:** is_detail
- **Comments:**
  > Function:
  > Packs the object's data into an array based on the detail level requested.
  > Parameters:
  > is_detail : bool
  > A flag indicating whether to include detailed information in the packed data.
  > If true, additional properties such as normal vector and transformation matrix are included.
  > Returns:
  > Array
  > An array containing the object's basic or detailed data.
  > When `is_detail` is true, the array includes: [@id, @type, @area_m, @normal, transformation_vs_3d].
  > When `is_detail` is false, only basic data is included: [@id, @type, @area_m].

---


---


---

## <a id="moosasnanji-rb"></a>MoosasNanji.rb

### Classes

#### <a id="moosasnanji-rb-class-moosasnanji"></a>Class: `MoosasNanji`

| Method | Type | Parameters |
|--------|------|------------|
| `self.input_box` | Class Method | None |

##### Method Details

###### <a id="moosasnanji-rb-class-moosasnanji-method-self-input_box"></a>`self.input_box`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Displays an input dialog box to collect climate and internal load parameters for Antarctic building conditions.
  > Parameters:
  > None
  > Returns:
  > Array: An array of strings containing user-input values corresponding to the following prompts:
  > - "人员密度:" (Occupant density)
  > - "新风量:" (Fresh air volume)
  > - "灯光密度:" (Lighting density)
  > - "设备能耗密度:" (Equipment energy consumption density)
  > - "室外平均温度:" (Average outdoor temperature)
  > - "极端低温:" (Extreme low temperature)
  > - "大风天气:" (High wind conditions)
  > - "太阳辐射:" (Solar radiation)
  > - "有效天空温度:" (Effective sky temperature)
  > - "极昼极夜现象:" (Polar day and night phenomenon)
  > - "降雨量:" (Precipitation)
  > Returns nil if the user cancels the input dialog.

---


---


---

## <a id="moosasnsga2-rb"></a>MoosasNSGA2.rb

### Classes

#### <a id="moosasnsga2-rb-class-nsga2"></a>Class: `NSGA2`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | optimizer, num_parameters, x_bounds, num_objectives, population_size, preference, open_preference, mutation_rate, crossover_rate |
| `update_generation` | Instance Method | i_generations |
| `fast_nondominated_sort` | Instance Method | _P |
| `crowding_distance_assignment` | Instance Method | front |
| `rank_assigment` | Instance Method | front |
| `sort_objective` | Instance Method | _P, obj_idx |
| `sort_crowding` | Instance Method | _P |
| `crowded_comparison` | Instance Method | s1, s2 |
| `make_new_pop` | Instance Method | _P |
| `random_choice` | Instance Method | _P |
| `update_view` | Instance Method | generation, _P |
| `self.test` | Class Method | None |

##### Method Details

###### <a id="moosasnsga2-rb-class-nsga2-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** optimizer, num_parameters, x_bounds, num_objectives, population_size, preference, open_preference, mutation_rate, crossover_rate
- **Comments:**
  > """
  > Function
  > Initialize the optimizer with given parameters and create an initial population of solutions.
  > This constructor sets up the optimization environment by configuring the optimizer settings,
  > bounds, population size, genetic algorithm parameters, and preference options. It also
  > initializes the solution pools and generates an initial random population that is evaluated
  > immediately. A timer is started to trigger后续 optimization steps asynchronously.
  > Parameters
  > optimizer : Object
  > The optimization engine or solver used to evaluate solutions.
  > num_parameters : Integer
  > Number of decision variables in each solution.
  > x_bounds : Array[Array[Numeric]]
  > Bounds for each parameter, where x_bounds[i][0] and x_bounds[i][1] are
  > the lower and upper bounds for the i-th parameter.
  > num_objectives : Integer
  > Number of objectives to optimize (used in multi-objective optimization).
  > population_size : Integer
  > Number of individuals in the main population.
  > preference : Any, optional
  > User preference information used to guide the search (default is None).
  > open_preference : Boolean, optional
  > Flag indicating whether preference-based guidance is enabled (default is True).
  > mutation_rate : Float, optional
  > Probability of mutation in the genetic operations (default is 0.2).
  > crossover_rate : Float, optional
  > Probability of crossover in the genetic operations (default is 1.0).
  > Returns
  > None
  > This method initializes the instance attributes and does not return a value.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-update_generation"></a>`update_generation`
- **Type:** Instance Method
- **Parameters:** i_generations
- **Comments:**
  > """
  > Function
  > Update the current generation in an evolutionary algorithm using non-dominated sorting and crowding distance assignment.
  > This method performs one iteration of the generational update process in a multi-objective optimization algorithm (e.g., NSGA-II).
  > It combines parent and offspring populations, applies fast non-dominated sorting and crowding distance assignment to select the best individuals,
  > updates the population for the next generation, records generation data, and generates a new offspring population.
  > Parameters
  > i_generations : Integer
  > The index of the current generation (0-based). Used for tracking progress and storing generation-specific data.
  > Returns
  > None
  > This method modifies the object's internal state (including @_P, @_Q, @generations_data) and does not return a value.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-fast_nondominated_sort"></a>`fast_nondominated_sort`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > Function:
  > Performs fast non-dominated sorting on a population of individuals.
  > This algorithm partitions the population into fronts based on dominance
  > relationships, where each front contains solutions that are not dominated
  > by any other solution within the same front. Used primarily in multi-objective
  > optimization algorithms such as NSGA-II.
  > Parameters:
  > _P : Array
  > An array of individuals (solutions) to be sorted. Each individual must
  > implement the `can_dominate` method, which determines whether the
  > individual dominates another in terms of objective values.
  > Returns:
  > Array of Arrays
  > A list of fronts, where each front is an array of individuals.
  > The first front contains the non-dominated individuals (Pareto front),
  > the second front contains individuals dominated only by those in the
  > first front, and so on. Individuals in later fronts are progressively
  > more dominated.

---

###### <a id="moosasnsga2-rb-class-nsga2-method-crowding_distance_assignment"></a>`crowding_distance_assignment`
- **Type:** Instance Method
- **Parameters:** front
- **Comments:**
  > """
  > Function
  > Assigns crowding distance values to individuals in a front for diversity preservation in multi-objective optimization.
  > The crowding distance measures how close an individual is to its neighbors in the objective space; larger distances
  > indicate more isolated (and thus more diverse) solutions. Boundary points are assigned infinite distance to ensure selection.
  > Parameters
  > front : Array
  > An array of individual objects (typically solutions in a Pareto front). Each individual must have:
  > - `distance` attribute: to store computed crowding distance.
  > - `objectives` array: containing objective function values for that individual.
  > num_objectives : Integer (via instance variable @num_objectives)
  > The number of objectives being optimized. Used to iterate over each objective dimension.
  > Attributes Modified
  > front[i].distance : Float
  > Sets the crowding distance of each individual in the front. Boundary individuals receive Float::MAX,
  > while internal individuals receive a normalized sum of distances to neighbors across all objectives.
  > Returns
  > None
  > This method modifies the `distance` attribute of individuals in the `front` array in place and returns nothing.
  > Notes
  > - The method assumes minimization of all objectives.
  > - For each objective, the front is sorted, and the extreme (boundary) solutions are assigned maximum distance to promote inclusion.
  > - The range normalization prevents division by zero by setting minimum range to 1.0.
  > - Commented code suggests optional preference-based ranking that is currently inactive.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-rank_assigment"></a>`rank_assigment`
- **Type:** Instance Method
- **Parameters:** front
- **Comments:**
  > """
  > Function
  > Assigns a rank to each element in the front based on the squared normalized error
  > between its objectives and a given preference vector. Only executed if open_preference
  > is enabled.
  > Parameters
  > front : Array
  > An array of objects, each containing an `objectives` attribute (array of numerical
  > values representing objective scores) and a `rank` attribute to be updated.
  > Returns
  > nil
  > This method does not return a value. It modifies the `rank` attribute of each
  > element in place. If `@open_preference` is false or nil, the method returns early
  > with no modifications.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-sort_objective"></a>`sort_objective`
- **Type:** Instance Method
- **Parameters:** _P, obj_idx
- **Comments:**
  > """
  > Function
  > Sorts a list of objects based on the specified objective value in ascending order using bubble sort.
  > Parameters
  > _P : Array
  > An array of objects, each having an `objectives` attribute which is an array or collection
  > containing objective values.
  > obj_idx : int
  > The index of the objective value within the `objectives` array to sort by.
  > Returns
  > None
  > This method sorts the array `_P` in place and does not return a value.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-sort_crowding"></a>`sort_crowding`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > """
  > Function
  > Sorts an array of solutions based on crowding distance using a bubble sort variant.
  > This method performs a descending sort of the input array `_P` by comparing
  > individuals based on their crowding distance via the `crowded_comparison` function.
  > Individuals with higher crowding distance are placed earlier in the array.
  > Parameters
  > _P : Array
  > An array of solutions (typically candidate solutions in multi-objective optimization),
  > where each element is expected to have a defined crowding distance for comparison.
  > The array is sorted in-place.
  > Returns
  > None
  > The method modifies the input array `_P` in-place and does not return a value.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-crowded_comparison"></a>`crowded_comparison`
- **Type:** Instance Method
- **Parameters:** s1, s2
- **Comments:**
  > """
  > Function
  > crowded_comparison
  > Compares two solutions (s1 and s2) based on rank and crowding distance
  > for use in multi-objective optimization algorithms (e.g., NSGA-II).
  > Solutions with lower rank are preferred. If ranks are equal, solutions
  > with greater crowding distance are favored to promote diversity.
  > Parameters
  > s1 : object
  > First solution object with attributes 'rank' (Pareto front rank) and 'distance' (crowding distance).
  > s2 : object
  > Second solution object with same attributes as s1.
  > Returns
  > int
  > Returns 1 if s1 is better than s2, -1 if s2 is better than s1, and 0 if both are equally good.
  > Comparison is first based on rank (lower is better), then on crowding distance (higher is better).
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-make_new_pop"></a>`make_new_pop`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > """
  > Function
  > make_new_pop
  > Generates a new population (_Q) through genetic operations of crossover and mutation
  > based on the given parent population (_P). The size of the new population matches
  > that of the parent population. Selection is guided by crowded comparison, ensuring
  > diversity and elitism in the selection process.
  > Parameters
  > _P : Array
  > The parent population, represented as an array of solution objects. Each solution
  > object must support methods such as `crossover`, `mutate`, and `evaluate_solution`.
  > These solutions are used to generate offspring via genetic operators.
  > Returns
  > Array
  > A new population (_Q) of the same size as _P, consisting of newly generated
  > offspring solutions. Each offspring is produced through crossover (with probability
  > @crossover_rate) and optionally mutation (with probability @mutation_rate), followed
  > by evaluation of the solution's fitness.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-random_choice"></a>`random_choice`
- **Type:** Instance Method
- **Parameters:** _P
- **Comments:**
  > Function
  > random_choice : Returns a randomly selected element from the input array.
  > Parameters
  > _P : Array
  > The input array from which a random element will be selected.
  > Returns
  > Object
  > A randomly chosen element from the array _P.

---

###### <a id="moosasnsga2-rb-class-nsga2-method-update_view"></a>`update_view`
- **Type:** Instance Method
- **Parameters:** generation, _P
- **Comments:**
  > """
  > Function
  > update_view
  > Updates the current view of the optimization process by sending solution data to the MoosasOptimizer visualization interface.
  > Parameters
  > generation : Integer
  > The current generation index in the optimization process. Used to track progress and label the current iteration.
  > _P : Array<Struct or Object>
  > An array of solution objects, each containing at least two attributes:
  > - `objectives`: an array or list of objective function values.
  > - `x`: an array or list of decision variables (solution vector).
  > Returns
  > nil
  > This method does not return a value. It sends data asynchronously to MoosasOptimizer.update_view for visualization purposes.
  > """

---

###### <a id="moosasnsga2-rb-class-nsga2-method-self-test"></a>`self.test`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > A class method that initializes and runs an NSGA-II (Non-dominated Sorting Genetic Algorithm) optimization process
  > with predefined parameters for a multi-objective optimization problem.
  > Parameters:
  > None
  > Returns:
  > None : This method does not return a value. It executes the NSGA2 algorithm instance with specified configuration
  > including number of parameters, bounds, objectives, population size, and generations.

---

#### <a id="moosasnsga2-rb-class-solution"></a>Class: `Solution`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | optimizer, num_parameters, x_bounds, num_objectives |
| `evaluate_solution` | Instance Method | None |
| `evaluate_solution_xuduo` | Instance Method | None |
| `evaluate_solution_thu_env_cn` | Instance Method | None |
| `evaluate_solution_sc_eco` | Instance Method | None |
| `evaluate_solution_paper_en` | Instance Method | None |
| `evaluate_solution_paper_cn` | Instance Method | None |
| `evaluate_solution_energy_df` | Instance Method | None |
| `evaluate_solution_demo` | Instance Method | None |
| `crossover` | Instance Method | other |
| `mutate` | Instance Method | None |
| `can_dominate` | Instance Method | other |
| `normalize` | Instance Method | None |
| `denormalize` | Instance Method | None |

##### Method Details

###### <a id="moosasnsga2-rb-class-solution-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** optimizer, num_parameters, x_bounds, num_objectives
- **Comments:**
  > Function
  > Initializes a new Solution instance with the given optimizer, number of parameters, parameter bounds,
  > and number of objectives. Sets up internal state including decision variables, objectives, ranking,
  > and a unique name based on a global solution counter.
  > Parameters
  > optimizer : str
  > The name of the optimizer used for optimization; will be modified to reference
  > the `evaluate_solution` method dynamically.
  > num_parameters : int
  > The number of decision variables (parameters) in the solution.
  > x_bounds : list of tuples
  > Bounds for each decision variable, where each tuple contains (lower_bound, upper_bound).
  > num_objectives : int
  > The number of objectives to be evaluated in the optimization problem.
  > Returns
  > None
  > This constructor does not return a value; it initializes instance variables.

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution"></a>`evaluate_solution`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution
  > Evaluates the solution by dynamically executing the optimizer function
  > referenced by the instance variable @optimizer_function_name.
  > Parameters
  > None
  > This method does not take any parameters. It relies on the instance
  > variable @optimizer_function_name to determine which function to evaluate.
  > Returns
  > Object
  > Returns the result of evaluating the function named in @optimizer_function_name.
  > The actual return type depends on the evaluated function's implementation.
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_xuduo"></a>`evaluate_solution_xuduo`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Evaluates the energy performance and shape factor for the Tsinghua Energy-Saving Building design using the MoosasPerformanceEvaluator.
  > Parameters:
  > None : This method does not take any explicit parameters. It operates on the instance variable `@x` which represents the design variables or configuration.
  > Returns:
  > None : The method updates the instance variable `@objectives` in place, where `@objectives[1]` is set to the computed energy performance (energy) and `@objectives[0]` is set to the computed shape factor (df). No value is returned.

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_thu_env_cn"></a>`evaluate_solution_thu_env_cn`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Evaluates the energy performance and economic cost of a given solution in the context of
  > Tsinghua University's environmental conditions. Updates the instance's objectives array
  > with computed economy as the first objective and energy as the second.
  > Parameters:
  > None
  > Returns:
  > None
  > The method updates the instance variable @objectives in place, where:
  > - @objectives[0] is set to the economic cost (eco)
  > - @objectives[1] is set to the energy performance (energy)

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_sc_eco"></a>`evaluate_solution_sc_eco`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution_sc_eco
  > Evaluates and assigns the shape coefficient (SC) and economic cost (ECO)
  > of the current solution using the MoosasPerformanceEvaluator.
  > Parameters
  > None
  > This method does not take any parameters. It operates on the instance
  > variable `@x` to compute performance metrics.
  > Returns
  > None
  > This method does not return a value. It updates the instance variable
  > `@objectives` where `@objectives[1]` is set to the computed shape
  > coefficient (sc) and `@objectives[0]` is set to the computed economic
  > cost (eco).
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_paper_en"></a>`evaluate_solution_paper_en`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution_paper_en
  > Evaluates the shape coefficient and economic cost for the current solution using paper-based evaluation method.
  > Parameters
  > None
  > This method does not accept any parameters. It operates on instance variables, specifically @x, which is expected to be set prior to invocation.
  > Returns
  > None
  > This method does not return a value. It updates the instance variable @objectives in place, assigning economic cost to @objectives[0] and shape coefficient to @objectives[1].
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_paper_cn"></a>`evaluate_solution_paper_cn`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution_paper_cn
  > Evaluate the solution based on energy consumption per square meter and average daylighting coefficient,
  > specifically for paper-related evaluation criteria.
  > Parameters
  > None
  > This method does not take any parameters. It operates on instance variables,
  > particularly `@x` (design solution vector) and updates `@objectives`.
  > Returns
  > None
  > The method updates the instance variable `@objectives` in place:
  > - `@objectives[0]`: economy value (e.g., energy consumption per square meter)
  > - `@objectives[1]`: spatial comfort or daylighting performance (e.g., average daylight coefficient)
  > Notes
  > This method relies on `MoosasPerformanceEvaluator.evaluate_sc_and_economy_paper` to compute both
  > sustainability (SC) and economic (eco) performance metrics from the solution encoded in `@x`.
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_energy_df"></a>`evaluate_solution_energy_df`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Evaluates the energy performance and daylight factor (DF) of a parametrically generated building model.
  > The method creates a building using a shape generator, performs a quick energy and daylight analysis,
  > stores the results in the instance variable `@objectives`, and then removes the generated model from the environment.
  > Execution time is measured and printed along with solution name, design variables, and objectives.
  > Parameters:
  > None : This method does not take any explicit parameters. It uses instance variables such as `@x` (design variables),
  > `@name` (solution identifier), and `@objectives` (to store evaluation results).
  > Returns:
  > None : The method does not return a value. It modifies the instance variable `@objectives` in place, where:
  > - `@objectives[0]` is set to the average daylight factor (scaled by 100),
  > - `@objectives[1]` is set to the average energy consumption.
  > Additionally, it prints execution time and evaluation data to standard output.

---

###### <a id="moosasnsga2-rb-class-solution-method-evaluate_solution_demo"></a>`evaluate_solution_demo`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > evaluate_solution_demo
  > Evaluates a solution by computing two objective values based on the instance variable @x[5]
  > and random noise. This method is typically used in multi-objective optimization contexts
  > to simulate objective function evaluations with stochastic components.
  > Parameters
  > None
  > This method does not accept any parameters. It uses the instance variable @x[5]
  > and generates random values using Ruby's rand() function.
  > Returns
  > None
  > The method modifies the instance variable @objectives in place, setting:
  > - @objectives[0]: A value derived from (@x[5]-2)/10 raised to the power of 1, scaled by 3,
  > with an offset of 5 and added random noise (between 0 and 2).
  > - @objectives[1]: A value derived from (@x[5]-1)/10 raised to the power of 1, scaled by 30,
  > with an offset of 50 and added random noise (between 0 and 20).
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-crossover"></a>`crossover`
- **Type:** Instance Method
- **Parameters:** other
- **Comments:**
  > Function:
  > Performs a crossover operation between this solution and another solution to generate a child solution.
  > The crossover is performed by selecting a random index and combining the parameter values from both parents
  > such that the child inherits parameters from the current solution up to the starting index,
  > and from the other solution beyond that index.
  > Parameters:
  > other : Solution
  > Another solution instance used as the second parent in the crossover operation.
  > It must have the same number of parameters and compatible bounds and objectives.
  > Returns:
  > Solution
  > A new Solution instance representing the child solution resulting from the crossover.
  > The child's parameter vector `x` is constructed by combining segments of the current solution's `x`
  > and the other solution's `x`, based on a randomly chosen crossover point.

---

###### <a id="moosasnsga2-rb-class-solution-method-mutate"></a>`mutate`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Randomly mutates one gene in the individual's parameter array by selecting a random parameter
  > and assigning it a new value uniformly sampled within the specified bounds for that parameter.
  > Parameters:
  > None
  > Returns:
  > None
  > Notes:
  > The method modifies the instance variable `@x` in place by randomly selecting one of the parameters
  > (indexed by `mutate_gene_i`) and replacing its value with a uniformly random value within the
  > lower and upper bounds defined in `@x_bounds`. This is typically used in evolutionary algorithms
  > to introduce genetic diversity.

---

###### <a id="moosasnsga2-rb-class-solution-method-can_dominate"></a>`can_dominate`
- **Type:** Instance Method
- **Parameters:** other
- **Comments:**
  > """
  > Function
  > Determine if the current solution dominates another solution in multi-objective optimization.
  > This method evaluates dominance based on objective values and rank. A solution is considered
  > to dominate another if it is no worse in all objectives and strictly better in at least one.
  > Additionally, if the current solution's rank is both lower than the other's and below a threshold
  > (0.1), it is considered dominant regardless of objective values, indicating proximity to a preferred region.
  > Parameters
  > other : Object
  > Another solution object to compare against. Must have attributes `rank` and `objectives`
  > where `objectives` is an array of numerical objective values.
  > Returns
  > bool
  > True if the current solution dominates the other solution; False otherwise.
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-normalize"></a>`normalize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Normalize the input parameters to the range [0, 1] based on given bounds.
  > If the lower and upper bounds are equal, the parameter is left unchanged.
  > Parameters
  > @x : Array[Numeric]
  > The array of original parameter values to be normalized.
  > @x_bounds : Array[[Numeric, Numeric]]
  > The array of bound pairs [lower_bound, upper_bound] for each parameter.
  > @num_parameters : Integer
  > The number of parameters to normalize, used to control iteration length.
  > @normal_x : Array[Numeric], optional
  > The array to store normalized parameter values. Modified in place.
  > Returns
  > None
  > This method modifies the instance variable @normal_x in place and does not return a value.
  > """

---

###### <a id="moosasnsga2-rb-class-solution-method-denormalize"></a>`denormalize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > denormalize
  > Denormalizes the normalized parameter values stored in `@normal_x` to their original scale
  > based on the specified bounds in `@x_bounds`, and stores the result in `@x`.
  > This method reverses the normalization process, transforming values from the [0, 1] range
  > (or similar normalized range) back to their original physical or logical range defined by
  > the lower and upper bounds for each parameter.
  > Parameters
  > None
  > This method does not take any arguments. It operates on instance variables:
  > - `@num_parameters`: Integer, number of parameters to denormalize.
  > - `@normal_x`: Array of Floats, normalized parameter values (typically in [0, 1]).
  > - `@x_bounds`: Array of Arrays, where each sub-array contains two elements:
  > [lower_bound, upper_bound] for the corresponding parameter.
  > - `@x`: Array of Floats, output array to store denormalized values.
  > Returns
  > None
  > This method modifies the instance variable `@x` in place and does not return a value.
  > """

---


---


---

## <a id="moosasoptimizer-rb"></a>MoosasOptimizer.rb

### Classes

#### <a id="moosasoptimizer-rb-class-moosasoptimizer"></a>Class: `MoosasOptimizer`

| Method | Type | Parameters |
|--------|------|------------|
| `self.init_controller` | Class Method | None |
| `self.show_ui` | Class Method | optimizer |
| `self.update_view` | Class Method | data |
| `self.set_record_filename` | Class Method | None |
| `self.nasg2_ready` | Class Method | None |

##### Method Details

###### <a id="moosasoptimizer-rb-class-moosasoptimizer-method-self-init_controller"></a>`self.init_controller`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Initializes the controller by setting the initialization flag.
  > Parameters
  > None
  > Returns
  > nil
  > This method does not return a value.
  > """

---

###### <a id="moosasoptimizer-rb-class-moosasoptimizer-method-self-show_ui"></a>`self.show_ui`
- **Type:** Class Method
- **Parameters:** optimizer
- **Comments:**
  > """
  > Function
  > show_ui
  > Displays a user interface dialog for interacting with an optimization process.
  > Sets up action callbacks to handle various UI events such as receiving messages,
  > starting optimization, updating generation count, and visualizing models.
  > Parameters
  > optimizer : str, optional
  > The name of the optimizer configuration to load. This determines which UI file (HTML)
  > is loaded from the MPath::UI directory. Default is "optimizer_thu_env_cn".
  > Returns
  > None
  > This method does not return a value. It initializes the UI, sets up callbacks,
  > and displays the dialog modally or non-modally depending on the operating system.
  > """

---

###### <a id="moosasoptimizer-rb-class-moosasoptimizer-method-self-update_view"></a>`self.update_view`
- **Type:** Class Method
- **Parameters:** data
- **Comments:**
  > """
  > Function
  > Updates the UI view with provided data and logs the update to a file.
  > Parameters
  > data : Hash or Array
  > The data structure containing information to be sent to the UI. It will be
  > converted to a JSON string and passed to the JavaScript function for updating
  > the interface.
  > Returns
  > nil
  > This method does not return a value. It performs side effects by executing
  > a JavaScript command in the dialog and appending the JSON data to a log file.
  > """

---

###### <a id="moosasoptimizer-rb-class-moosasoptimizer-method-self-set_record_filename"></a>`self.set_record_filename`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Sets the record file name based on the current timestamp and stores it in the class variable `@record_file_name`.
  > Parameters:
  > None
  > Returns:
  > String: The generated file path assigned to `@record_file_name`, combining the user's Desktop directory with a timestamped filename in the format "MOOSAS优化数据记录YYYY_MM_DD_HH_MM_SS.txt".

---

###### <a id="moosasoptimizer-rb-class-moosasoptimizer-method-self-nasg2_ready"></a>`self.nasg2_ready`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Execute the 'nasg2_ready' JavaScript function within the dialog context.
  > Parameters:
  > js_command : String
  > A string containing the JavaScript command to be executed, specifically 'nasg2_ready()'.
  > Returns:
  > The return value of the executed JavaScript command, as returned by the dialog's execute_script method.

---


---


---

## <a id="moosasperformanceevaluator-rb"></a>MoosasPerformanceEvaluator.rb

### Classes

#### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator"></a>Class: `MoosasPerformanceEvaluator`

| Method | Type | Parameters |
|--------|------|------------|
| `self.evaluate_sc_and_economy` | Class Method | x |
| `self.evaluate_sc_and_economy_rectangle` | Class Method | x |
| `self.evaluate_sc_and_economy_triangle` | Class Method | x |
| `self.evaluate_sc_and_economy_l_shape` | Class Method | x |
| `self.evaluate_sc_and_economy_spill_shape` | Class Method | x |
| `self.evaluate_sc_and_economy_paper` | Class Method | x |
| `self.paper_calculate_floor_info` | Class Method | w, w1, w3, d1, d2, h, we, ws, ww, wn |
| `self.evaluate_thu_env_sc_and_economy` | Class Method | x |
| `self.calculate_thu_env_floor_info` | Class Method | w, w1, w3, d1, d2, h, we, ws, ww, wn |
| `self.evaluate_thu_env_energy_and_economy` | Class Method | x |
| `self.calculate_thu_env_floor_zone_and_floor` | Class Method | w, w1, w3, d1, d2, h, we, ws, ww, wn |
| `self.evaluate_xuduo_energy_and_df` | Class Method | params |

##### Method Details

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy"></a>`self.evaluate_sc_and_economy`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Evaluates the structural and economic performance of a given shape based on its type.
  > Dispatches to specific evaluation methods depending on the shape type indicated by the first element of the input array.
  > Parameters:
  > x : Array
  > An array where the first element represents the shape type (0: rectangle, 1: triangle, 2: L-shape, 3: concave shape),
  > and subsequent elements contain shape-specific parameters. The array is expected to have numerical values.
  > Returns:
  > result : Object or nil
  > The result of the evaluation from the corresponding shape-specific method.
  > Returns nil if the shape type is not recognized or does not match any defined cases.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy_rectangle"></a>`self.evaluate_sc_and_economy_rectangle`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Evaluate the shape coefficient (sc) and economic cost per square meter (eco) for a rectangular building design.
  > Parameters:
  > x : Array[Numeric]
  > An array containing design parameters for the building, where:
  > - x[1] : Numeric, length of the first side (l1)
  > - x[2] : Numeric, length of the second side (l2)
  > - x[3] : Numeric, number of floors (n), will be rounded to integer
  > - x[4] : Numeric, height of each floor (h)
  > - x[5] : Numeric, not used in current computation (t)
  > - x[6] : Numeric, window-to-wall ratio (WWR) for the east facade
  > - x[7] : Numeric, WWR for the south facade
  > - x[8] : Numeric, WWR for the west facade
  > - x[9] : Numeric, WWR for the north facade
  > Returns:
  > Array[Numeric]
  > A two-element array containing:
  > - sc : Numeric, shape coefficient defined as the ratio of total exterior surface area (walls, windows, roof) to building volume.
  > - eco : Numeric, average material cost per square meter, calculated as the weighted sum of wall, window, roof, and floor costs divided by total surface area. Costs are assumed as:
  > - 1400 per unit area for walls,
  > - 1800 per unit area for windows,
  > - 1000 per unit area for roof,
  > - 800 per unit area for floor.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy_triangle"></a>`self.evaluate_sc_and_economy_triangle`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Evaluates the shape coefficient (SC) and economic cost per square meter of materials for a triangular L-shaped building structure based on geometric and window-to-wall ratio (WWR) parameters.
  > Parameters:
  > x : Array<Numeric>
  > An array containing input parameters for the evaluation, where:
  > - x[1] (l1): Length of one side of the triangular base (in meters).
  > - x[2] (l2): Length of the other side of the triangular base (in meters).
  > - x[3] (n): Number of floors (rounded to nearest integer).
  > - x[4] (h): Floor height (in meters).
  > - x[5] (t): Not used in current computation.
  > - x[6] (wwr_east): Window-to-wall ratio for the east-facing wall (0 to 1).
  > - x[7] (wwr_south): Window-to-wall ratio for the south-facing wall (0 to 1).
  > - x[8] (wwr_west): Window-to-wall ratio for the west-facing wall (0 to 1).
  > - x[9] (wwr_north): Window-to-wall ratio for the north-facing wall (0 to 1).
  > Returns:
  > Array<Float>
  > A two-element array containing:
  > - sc (Float): Shape coefficient, defined as the ratio of total exterior surface area (walls, windows, roof) to building volume.
  > - eco (Float): Weighted average material cost per square meter of total envelope area, calculated using fixed unit costs for walls (1400), windows (1800), roof (1000), and floor (800).

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy_l_shape"></a>`self.evaluate_sc_and_economy_l_shape`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Evaluates the shape coefficient (sc) and average material cost per square meter (eco)
  > for an L-shaped building with concave geometry based on given design parameters.
  > Parameters:
  > x : array-like
  > A list or array containing the following elements in order:
  > [undefined, l1, l2, n, h, t, wwr_east, wwr_south, wwr_west, wwr_north]
  > - l1 : float
  > Length of the primary wing of the L-shaped building (x-direction).
  > - l2 : float
  > Length of the secondary wing of the L-shaped building (y-direction).
  > - n : float
  > Number of floors; will be rounded to the nearest integer.
  > - h : float
  > Floor-to-floor height.
  > - t : float
  > Thickness of structural elements (not used in current computation).
  > - wwr_east : float
  > Window-to-wall ratio on the east façade (between 0 and 1).
  > - wwr_south : float
  > Window-to-wall ratio on the south façade (between 0 and 1).
  > - wwr_west : float
  > Window-to-wall ratio on the west façade (between 0 and 1).
  > - wwr_north : float
  > Window-to-wall ratio on the north façade (between 0 and 1).
  > Returns:
  > list of float
  > A two-element list containing:
  > - sc : float
  > Shape coefficient, defined as the ratio of total exterior surface area
  > (walls, windows, and roof) to the building volume.
  > - eco : float
  > Average material cost per square meter of total exterior envelope area,
  > calculated as a weighted sum of wall, window, roof, and floor costs,
  > normalized by the total envelope area. Cost coefficients:
  > wall = 1400, window = 1800, roof = 1000, floor = 800 (arbitrary units).

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy_spill_shape"></a>`self.evaluate_sc_and_economy_spill_shape`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function
  > Evaluate the shape coefficient and economic cost per square meter of building materials
  > based on geometric and window-to-wall ratio (WWWR) parameters. This method computes
  > the volume, wall area, window area, floor area, and roof area to derive the shape
  > coefficient (SC) and economy (ECO) metrics.
  > Parameters
  > x : Array
  > Input array containing 10 elements in the following order:
  > - x[0]: Not used
  > - x[1] (l1): Length of the building in the east-west direction (float)
  > - x[2] (l2): Length of the building in the north-south direction (float)
  > - x[3] (n): Number of floors, rounded to nearest integer (numeric)
  > - x[4] (h): Height of each floor (float)
  > - x[5] (t): Not used
  > - x[6] (wwr_east): Window-to-wall ratio for the east facade (float, 0-1)
  > - x[7] (wwr_south): Window-to-wall ratio for the south facade (float, 0-1)
  > - x[8] (wwr_west): Window-to-wall ratio for the west facade (float, 0-1)
  > - x[9] (wwr_north): Window-to-wall ratio for the north facade (float, 0-1)
  > Returns
  > Array
  > A two-element array containing:
  > - sc (float): Shape coefficient, defined as the ratio of total exterior surface area
  > (walls + windows + roof) to building volume.
  > - eco (float): Economic cost per square meter of building envelope materials,
  > calculated as a weighted average of material costs for walls (1400), windows (1800),
  > roof (1000), and floor (800) based on their respective areas.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_sc_and_economy_paper"></a>`self.evaluate_sc_and_economy_paper`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function
  > Evaluates the structural compactness (shape coefficient) and economic cost of a building design based on geometric parameters, using predefined window-to-wall ratios and floor height. The method computes integrated energy performance and material cost metrics across four floors.
  > Parameters
  > x : Array<Numeric>
  > An array of eight numeric values representing design variables:
  > - x[0] : w1 - Width parameter 1 (e.g., floor width in meters)
  > - x[1] : w3 - Width parameter 3
  > - x[2] : d21 - Depth of second floor in east-west direction
  > - x[3] : d31 - Depth of third floor in east-west direction
  > - x[4] : d41 - Depth of fourth floor in east-west direction
  > - x[5] : d22 - Depth of second floor in north-south direction
  > - x[6] : d32 - Depth of third floor in north-south direction
  > - x[7] : d42 - Depth of fourth floor in north-south direction
  > Returns
  > Array<Numeric>
  > A two-element array containing:
  > - energy : A derived energy performance metric based on the shape coefficient (sc), calculated as `(sc * 100)**3 / 20 - 140`
  > - eco : A normalized economic cost index based on material costs per square meter, transformed as `(eco_normalized - 1000)**3 / 1000 + 680`, where `eco_normalized` is the weighted average cost of wall, window, roof, and floor materials

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-paper_calculate_floor_info"></a>`self.paper_calculate_floor_info`
- **Type:** Class Method
- **Parameters:** w, w1, w3, d1, d2, h, we, ws, ww, wn
- **Comments:**
  > Function:
  > Calculate floor-related geometric and architectural metrics for the Tsinghua Energy-Saving Building, including floor area, wall area, window area, and volume.
  > Parameters:
  > w : float
  > Total width of the floor in the east-west direction.
  > w1 : float
  > Width offset on one side of the floor (e.g., structural or design margin).
  > w3 : float
  > Width offset on the opposite side of the floor (e.g., structural or design margin).
  > d1 : float
  > Total depth of the floor in the north-south direction.
  > d2 : float
  > Depth reduction due to recessed or non-rectangular sections of the floor.
  > h : float
  > Height of the floor.
  > we : float
  > Window-to-wall ratio on the east-facing wall.
  > ws : float
  > Window-to-wall ratio on the south-facing wall.
  > ww : float
  > Window-to-wall ratio on the west-facing wall.
  > wn : float
  > Window-to-wall ratio on the north-facing wall.
  > Returns:
  > list of float
  > A list containing four calculated values:
  > - area (float): Net floor area after subtracting recessed regions.
  > - wall_area (float): Total exposed wall area excluding windows.
  > - window_area (float): Total area of all windows on the perimeter walls.
  > - volume (float): Volume of the floor space.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_thu_env_sc_and_economy"></a>`self.evaluate_thu_env_sc_and_economy`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > Function:
  > Evaluates the environmental performance and economic cost of a building's envelope
  > based on floor-level geometric and construction data. This method computes the shape
  > coefficient (SC) and the total envelope construction cost per square meter.
  > Parameters:
  > x : Array<Hash>
  > An array of floor-level configuration objects, where each element contains
  > geometric or structural parameters required for evaluating individual floors.
  > The exact structure is passed to `calculate_thu_env_floor_info` for processing.
  > Returns:
  > Array<Numeric>
  > A two-element array containing:
  > - sc (Numeric): The shape coefficient of the building, defined as 0.9 times
  > the total outer surface area divided by the building volume.
  > - eco (Numeric): The estimated total economic cost of the building envelope,
  > calculated using fixed unit costs for wall and window components.
  > Specifically: 350 * wall + 1250 * window_wse + 1250 * window_n.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-calculate_thu_env_floor_info"></a>`self.calculate_thu_env_floor_info`
- **Type:** Class Method
- **Parameters:** w, w1, w3, d1, d2, h, we, ws, ww, wn
- **Comments:**
  > Function:
  > Calculate floor-related geometric and environmental parameters for the Tsinghua Energy-Saving Building, including area, wall area, window areas, and volume.
  > Parameters:
  > w : float
  > Total width of the floor plan.
  > w1 : float
  > Width offset on one side of the floor plan.
  > w3 : float
  > Width offset on the opposite side of the floor plan.
  > d1 : float
  > Total depth of the floor plan.
  > d2 : float
  > Depth offset or recess in the floor plan.
  > h : float
  > Height of the floor.
  > we : float
  > Window-to-wall ratio on the east facade.
  > ws : float
  > Window-to-wall ratio on the south facade.
  > ww : float
  > Window-to-wall ratio on the west facade.
  > wn : float
  > Window-to-wall ratio on the north facade.
  > Returns:
  > list of float
  > A list containing the following calculated values:
  > - area (float): Net floor area.
  > - wall_area (float): Total exterior wall area excluding windows.
  > - window_area_wse (float): Total window area on west, south, and east facades, including both main and recessed surfaces.
  > - window_area_n (float): Window area on the north facade.
  > - volume (float): Total interior volume of the floor.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_thu_env_energy_and_economy"></a>`self.evaluate_thu_env_energy_and_economy`
- **Type:** Class Method
- **Parameters:** x
- **Comments:**
  > """
  > Function
  > evaluate_thu_env_energy_and_economy
  > Evaluate the energy efficiency and economic cost of building envelope based on floor-level geometric and architectural parameters.
  > This method computes the shape coefficient (related to energy performance) and the total construction cost of the envelope components.
  > Parameters
  > x : Array<Array<Numeric>>
  > A nested array where each sub-array represents parameters for a building floor.
  > These parameters are passed to `calculate_thu_env_floor_info` to derive floor-specific data such as area, wall area, window areas, etc.
  > Returns
  > Array<Numeric>
  > A two-element array containing:
  > - energy : Numeric
  > A metric representing the building's energy performance, calculated as the product of 0.9 times the outer surface area divided by volume, scaled by 600.
  > - eco : Numeric
  > An estimate of the total economic cost of the building envelope, calculated based on unit costs of walls (350 per unit area),
  > west/south/east windows (1250 per unit area), and north windows (1250 per unit area).
  > """

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-calculate_thu_env_floor_zone_and_floor"></a>`self.calculate_thu_env_floor_zone_and_floor`
- **Type:** Class Method
- **Parameters:** w, w1, w3, d1, d2, h, we, ws, ww, wn
- **Comments:**
  > Function:
  > Calculate and return geometric and environmental zone properties for a thermal environment floor space,
  > including area, wall area, window areas on different orientations, and volume. Constructs associated
  > MoosasFace and MoosasSpace objects to represent the floor, ceiling, and spatial volume.
  > Parameters:
  > w : float
  > Width of the main space (in inches).
  > w1 : float
  > Offset or cutout dimension on one side of the width.
  > w3 : float
  > Offset or cutout dimension on the opposite side of the width.
  > d1 : float
  > Depth of the main space (in inches).
  > d2 : float
  > Inner depth reduction, representing an inset or recessed area (in inches).
  > h : float
  > Height of the space (in inches).
  > we : float
  > Window-to-wall ratio on the east-facing walls.
  > ws : float
  > Window-to-wall ratio on the south-facing walls.
  > ww : float
  > Window-to-wall ratio on the west-facing walls.
  > wn : float
  > Window-to-wall ratio on the north-facing walls.
  > Returns:
  > list of float
  > A list containing the following calculated values:
  > - area: Floor area in square meters.
  > - wall_area: Total exposed wall area in square inches.
  > - window_area_wse: Total window area on south, east, and west faces in square inches.
  > - window_area_n: Window area on the north face in square inches.
  > - volumn: Volume of the space in cubic inches.

---

###### <a id="moosasperformanceevaluator-rb-class-moosasperformanceevaluator-method-self-evaluate_xuduo_energy_and_df"></a>`self.evaluate_xuduo_energy_and_df`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Evaluates the energy consumption and daylight factor (DF) of a building model based on input parameters.
  > This method constructs a 3D geometric model using the Moosas modeling system, simulates its energy performance,
  > and calculates average daylight factors across spaces. The results are returned as energy use intensity (EUI)
  > and a normalized daylight metric.
  > Parameters:
  > params : Array<Numeric>
  > An array of numeric parameters used to define the building geometry and properties:
  > - params[0]: Base width (w) of the building footprint.
  > - params[1]: Multiplier for dimension 'a' (a = w * params[1]).
  > - params[2]: Multiplier for dimension 'b' (b = w * params[2]).
  > - params[3]: Rate determining vertical offset (c_r), used to compute c = (50 - z) * c_r if z < 50.
  > - params[4]: Multiplier for extension 'x' (x = w * params[4]), affects floor plan protrusion.
  > - params[5]: Multiplier for extension 'y' (y = w * params[5]), affects floor plan protrusion.
  > - params[6]: Ratio determining starting floor height for special space types (z_r).
  > - params[7]: Window-to-wall ratio (WWWR) for the south facade.
  > - params[8]: Window-to-wall ratio (WWWR) for the west facade.
  > - params[9]: Window-to-wall ratio (WWWR) for the east facade.
  > Note: North facade WWR is fixed at 0.2.
  > Returns:
  > Array<Numeric>
  > A two-element array containing:
  > - eui (Numeric): Energy Use Intensity in kWh/m², calculated from total simulated energy demand.
  > - ave_df (Numeric): Adjusted average daylight factor; normalized such that values between 3 and 8 yield
  > scores decreasing from 10, while values outside this range are penalized with an added offset of 10.
  > 第一步，生成MoosasModel

---


---


---

## <a id="moosasradiance-rb"></a>MoosasRadiance.rb

### Classes

#### <a id="moosasradiance-rb-class-moosasradiance"></a>Class: `MoosasRadiance`

| Method | Type | Parameters |
|--------|------|------------|
| `self.calculate_radiance` | Class Method | None |
| `self.calculate_position_radiance` | Class Method | position, model, cum_sky |
| `self.calculate_grid_radiance` | Class Method | grids |
| `self.intersection` | Class Method | ray, model |

##### Method Details

###### <a id="moosasradiance-rb-class-moosasradiance-method-self-calculate_radiance"></a>`self.calculate_radiance`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Performs a solar radiance analysis on selected or generated grids within the SketchUp model.
  > If no valid grids are found in the current selection, the method attempts to generate them.
  > After calculating radiance values, it visualizes results using a color scale and updates the selection.
  > Parameters:
  > None
  > Returns:
  > None
  > The method does not return a value. It modifies the model state by performing radiance calculations,
  > updating the selection with grid entities, and rendering a color-coded visualization panel.

---

###### <a id="moosasradiance-rb-class-moosasradiance-method-self-calculate_position_radiance"></a>`self.calculate_position_radiance`
- **Type:** Class Method
- **Parameters:** position, model, cum_sky
- **Comments:**
  > """
  > Function
  > calculate_position_radiance : float
  > Calculates the total radiance at a given position by testing visibility
  > against a cumulative sky model. Radiance is accumulated from sky segments
  > that are directly visible (i.e., not obstructed by geometry).
  > Parameters
  > position : Geom::Point3d or Array-like or nil
  > The 3D position in space where radiance is to be calculated.
  > If nil or false, the function returns 0.
  > model : Sketchup::Model or Array<Face>
  > The 3D model or a collection of faces used for ray intersection testing.
  > If it is a Sketchup::Model, raytest is performed using the model's geometry.
  > Otherwise, a custom intersection method is used with the provided face list.
  > cum_sky : Array<Array<Geom::Point3d, Float>>
  > A list of sky patches, where each element is an array containing:
  > - [0] : Geom::Point3d representing the direction/position of the sky patch
  > - [1] : Float representing the radiance value of that sky patch
  > Returns
  > Float
  > The total radiance at the given position, summed over all unobstructed
  > sky patches. Returns 0 if the position is nil, false, or no valid
  > intersections could be computed.
  > """
  > model = Sketchup.active_model

---

###### <a id="moosasradiance-rb-class-moosasradiance-method-self-calculate_grid_radiance"></a>`self.calculate_grid_radiance`
- **Type:** Class Method
- **Parameters:** grids
- **Comments:**
  > """
  > Function
  > calculate_grid_radiance
  > Calculate solar radiation values for a set of grids in the SketchUp model based on sky luminance data and grid geometry.
  > The method computes radiance at each node of the grid by projecting cumulative sky radiation onto grid normals, stores
  > results in attribute dictionaries, updates min/max/average statistics, and triggers visualization via coloring.
  > Parameters
  > grids : Array<Sketchup::Group>
  > An array of SketchUp group entities representing grids. Each grid must contain an attribute dictionary named "grid"
  > with keys including "nodes" (2D array of 3D coordinates), "norm" (normal vector), and optionally "id". The grids are
  > processed sequentially to compute radiance values at each node.
  > Returns
  > Array<Array<Array<Float>>>
  > A 3D array where each element corresponds to a grid, containing a 2D matrix (rows x columns) of radiance values
  > (in kWh/m²) calculated at each node. This result can be used for further analysis or visualization.
  > """

---

###### <a id="moosasradiance-rb-class-moosasradiance-method-self-intersection"></a>`self.intersection`
- **Type:** Class Method
- **Parameters:** ray, model
- **Comments:**
  > Function:
  > Determines if a given ray intersects with any face of a 3D model.
  > Parameters:
  > ray : Array
  > A two-element array representing the ray, where the first element is the origin
  > (a Geom::Point3d or array-like point) and the second element is the direction vector
  > (a Geom::Vector3d or array-like vector).
  > model : Enumerable
  > An enumerable collection of faces (e.g., SketchUp faces) that represent the 3D model.
  > Each face is expected to have a `normal`, `vertices`, and `classify_point` method.
  > Returns:
  > Boolean
  > Returns true if the ray intersects any face of the model at a point inside the face
  > (not on edge or corner), and the intersection occurs in the positive direction of the ray.
  > Returns false if no such intersection exists, including cases where the ray is parallel
  > to the face or intersects behind the ray origin.

---


---


---

## <a id="moosasrender-rb"></a>MoosasRender.rb

### Classes

#### <a id="moosasrender-rb-class-moosasrender"></a>Class: `MoosasRender`

| Method | Type | Parameters |
|--------|------|------------|
| `self.update_define_materials` | Class Method | face, cat |
| `self.mark_face` | Class Method | cat |
| `self.visualize_repeat` | Class Method | model |
| `self.visualize_entity_type` | Class Method | model |
| `self.disable_visualize_entity_type` | Class Method | model |
| `self.show_entity_type` | Class Method | model, type_index |
| `self.traverse_faces` | Class Method | entity, path, &func |
| `self.show_all_face` | Class Method | None |
| `self.show_space` | Class Method | model, id |
| `self.hide_all_face` | Class Method | None |
| `self.hide_glazing` | Class Method | None |
| `self.load_entity_materials` | Class Method | None |
| `self.moosas_material_lib` | Class Method | None |

##### Method Details

###### <a id="moosasrender-rb-class-moosasrender-method-self-update_define_materials"></a>`self.update_define_materials`
- **Type:** Class Method
- **Parameters:** face, cat
- **Comments:**
  > """
  > Function
  > Updates the defined materials mapping for a given face with the specified category.
  > Parameters
  > face : Sketchup::Face
  > The face entity whose persistent ID will be used as the key in the material mapping.
  > cat : Integer or String
  > The category identifier to associate with the face. If provided as a string,
  > it will be converted to an integer.
  > Returns
  > nil
  > This method does not return a value. It modifies the global `$define_materials` hash
  > by setting the entry keyed by `face.persistent_id` to the integer value of `cat`,
  > but only if `cat` exists as a key in the `@entity_materials` hash.
  > Notes
  > - The method ensures `@entity_materials` is loaded by calling `load_entity_materials`
  > if it is not already initialized.
  > - The update only occurs if the category (after type conversion) exists as a key
  > in the `@entity_materials` hash.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-mark_face"></a>`self.mark_face`
- **Type:** Class Method
- **Parameters:** cat
- **Comments:**
  > Function
  > Marks faces in the active SketchUp model selection by applying defined materials based on category mapping.
  > Applies a material with prefix 'moosas_' to both front and back of each face, backed up original materials if not already saved.
  > Parameters
  > cat : Object
  > A category identifier used to determine which materials to apply to the selected faces.
  > Expected to be used as a key in material definition lookups.
  > Returns
  > nil
  > This method does not return a value. It performs side effects by modifying face materials
  > and updating global state ($backup_materials, $define_materials).

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-visualize_repeat"></a>`self.visualize_repeat`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > """
  > Function
  > Toggle visualization state for a given model entity type. If already visualized,
  > it attempts to disable the visualization; otherwise, it attempts to enable it.
  > Parameters
  > model : object
  > The model entity type to be visualized or whose visualization is to be disabled.
  > Expected to be a valid entity type supported by the visualization system.
  > Returns
  > None
  > This method does not return a value. It performs side effects by modifying
  > the internal visualization state and attempting to visualize or hide the model.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-visualize_entity_type"></a>`self.visualize_entity_type`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > Function:
  > Visualizes the type of each face in the model by applying specific materials based on predefined entity types.
  > This method temporarily changes the material of faces to reflect their semantic classification (e.g., shading, surrounding),
  > stores original materials for later restoration, and marks the model as visualized.
  > Parameters:
  > model : Sketchup::Model
  > The SketchUp model object whose entities (specifically faces) will be traversed and visually marked according to their entity type.
  > Although passed as a parameter, the method internally uses Sketchup.active_model instead of this argument.
  > Returns:
  > None
  > This method does not return a value. It modifies the model's face materials and updates internal state (@backup_materials, @visulized).

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-disable_visualize_entity_type"></a>`self.disable_visualize_entity_type`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > Function:
  > Disables the visualization of entity types by restoring face materials to their original values
  > from a backup hash and marking the visualization state as inactive. This method traverses
  > all faces in the model's entities and resets their material and back_material properties
  > if a backup exists for the face.
  > Parameters:
  > model : Sketchup::Model
  > The SketchUp model whose entities are to be processed. If not provided or nil,
  > defaults to Sketchup.active_model within the method.
  > Returns:
  > nil
  > Returns nil if @visulized is false at the start of the method.
  > Otherwise, performs material restoration on faces and returns nil after completion.

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-show_entity_type"></a>`self.show_entity_type`
- **Type:** Class Method
- **Parameters:** model, type_index
- **Comments:**
  > """
  > Function
  > Displays faces of a specified type in the model while hiding all others.
  > Parameters
  > model : Sketchup::Model
  > The Sketchup model containing the faces to be processed.
  > type_index : Integer
  > The type index used to filter and show only faces matching this type.
  > Returns
  > None
  > This method does not return a value. It modifies the visibility of faces in the model.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-traverse_faces"></a>`self.traverse_faces`
- **Type:** Class Method
- **Parameters:** entity, path, &func
- **Comments:**
  > """
  > Function
  > Recursively traverses a hierarchy of SketchUp entities to find and process all Face objects.
  > This method is designed to walk through groups, component instances, and collections of entities,
  > applying a given function to each Sketchup::Face encountered. The traversal maintains the path
  > from the root to the current face, which can be passed to the provided function.
  > Parameters
  > entity : Sketchup::Entity or Enumerable
  > The starting entity or collection to traverse. Can be a single entity such as a Face,
  > Group, or ComponentInstance, or a collection such as Entities, Selection, or any Enumerable.
  > path : Array, optional
  > A list representing the ancestral path of groups or components leading to the current entity.
  > Used internally during recursion to track context. Defaults to an empty array.
  > func : Proc or lambda
  > A callable that will be invoked for each Sketchup::Face found. Its argument signature determines
  > how it's called:
  > - If `func.arity == 1`, it is called with just the face: `func.call(face)`
  > - Otherwise, it is called with both the face and the path: `func.call(face, path)`
  > Returns
  > None
  > This method does not return a value. It is intended for side effects via the provided function.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-show_all_face"></a>`self.show_all_face`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > show_all_face :
  > Displays all hidden faces in the active SketchUp model by setting their hidden attribute to false.
  > Parameters
  > None
  > This is a class method that operates on the active model's entities. It does not take any explicit parameters.
  > Returns
  > nil
  > This method does not return a value. It performs an action (modifying entity visibility) within the SketchUp model.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-show_space"></a>`self.show_space`
- **Type:** Class Method
- **Parameters:** model, id
- **Comments:**
  > """
  > Function
  > show_space
  > Finds the index of a space in the model by its ID, stores the index in a global variable,
  > and selects the walls of that space using an external module function.
  > Parameters
  > model : object
  > A model object that contains a collection of spaces. It is expected to have a `spaces`
  > attribute which behaves like a list or array of space objects.
  > id : int
  > The unique identifier of the space to be found within the model's spaces collection.
  > Returns
  > None
  > This method does not return any value. Its primary effect is modifying the global
  > variable `$space_select_index` and invoking `MMR.select_space_walls` to select walls
  > associated with the identified space.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-hide_all_face"></a>`self.hide_all_face`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Hides all faces within the active model's entities by traversing through them and setting their visibility to hidden.
  > Parameters:
  > None
  > Returns:
  > nil : This method does not return a value.

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-hide_glazing"></a>`self.hide_glazing`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Hides all glazing faces within the active SketchUp model by traversing the entities collection.
  > Parameters
  > None
  > This is a class method that operates on the active model's entities. It does not accept any parameters.
  > Returns
  > nil
  > This method does not return a value. It performs an action (hiding glazing faces) and returns nil implicitly.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-load_entity_materials"></a>`self.load_entity_materials`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Load and initialize entity-specific materials in the SketchUp model.
  > This method checks if entity materials have already been loaded into the class variable `@entity_materials`.
  > If not, it calculates a texture size based on the model's bounding box diagonal, then creates or updates
  > SketchUp materials for various building elements (e.g., walls, glazing, floors) using predefined image textures.
  > Each material is assigned a unique name prefixed with 'moosas_' and linked to a corresponding PNG texture file.
  > Parameters
  > None
  > Returns
  > Hash[int => String]
  > A hash mapping integer constants (from MoosasConstant) representing entity types to string identifiers
  > used in material naming and texture lookup. The keys are entity type constants, and the values are
  > lowercase string labels (e.g., "wall", "glazing") used to construct texture paths and material names.
  > """

---

###### <a id="moosasrender-rb-class-moosasrender-method-self-moosas_material_lib"></a>`self.moosas_material_lib`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Returns the material library for entities, initializing it if necessary.
  > Parameters:
  > None
  > Returns:
  > Hash: A hash containing entity materials. If the material library has not been initialized,
  > it is loaded by calling `load_entity_materials` before being returned. The instance
  > variable `@entity_materials` holds the material data.

---


---


---

## <a id="moosasshapegenerator-rb"></a>MoosasShapeGenerator.rb

### Classes

#### <a id="moosasshapegenerator-rb-class-moosasshapegenerator"></a>Class: `MoosasShapeGenerator`

| Method | Type | Parameters |
|--------|------|------------|
| `self.generate_parametric_building` | Class Method | params |
| `self.generate_rectangle_building` | Class Method | params |
| `self.generate_triangle_building` | Class Method | params |
| `self.generate_l_shape_building` | Class Method | params |
| `self.generate_spill_shape_building` | Class Method | params |
| `self.generate_paper_shape_building` | Class Method | params |
| `self.add_single_floor_spill` | Class Method | entities, il1, il2, il3, il4, il5, h1, h2, y_offset, with_window |
| `self.generate_face_wwr` | Class Method | entities, pts, wwr, with_window |
| `self.generate_thu_env_building` | Class Method | ls |
| `self.generate_xuduo_building` | Class Method | params |
| `self.test_xuduo` | Class Method | None |
| `self.test` | Class Method | type |

##### Method Details

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_parametric_building"></a>`self.generate_parametric_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Generates a parametric building based on the provided parameters. The type of building is determined by the first parameter, which specifies the shape (e.g., rectangle, triangle, L-shape, etc.). Depending on the type, the appropriate generator method is called to construct the building.
  > Parameters:
  > params : Array
  > An array of parameters used to define the building's properties. The first element (params[0]) is a numeric value that determines the building type (rounded to the nearest integer). Remaining elements are passed to the specific building generation method and may include dimensions, positions, or other shape-specific attributes.
  > Returns:
  > building : Object or nil
  > An instance of the generated building object corresponding to the specified type. If the type is not recognized or supported, returns nil.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_rectangle_building"></a>`self.generate_rectangle_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function
  > Generates a 3D rectangular building model in SketchUp with multiple floors and specified window-to-wall ratios (WWR) on each facade. The building is created as a group entity and optionally rotated around a vertical axis.
  > Parameters
  > params : Array
  > An array containing the following elements:
  > - [1] : Float
  > Length of the building along the x-axis (l1).
  > - [2] : Float
  > Width of the building along the y-axis (l2).
  > - [3] : Numeric
  > Number of floors (n), rounded to the nearest integer.
  > - [4] : Float
  > Height of each floor (h).
  > - [5] : Float
  > Rotation angle of the building in degrees (t).
  > - [6] : Float
  > Window-to-wall ratio for the east-facing facade (wwr_east).
  > - [7] : Float
  > Window-to-wall ratio for the south-facing facade (wwr_south).
  > - [8] : Float
  > Window-to-wall ratio for the west-facing facade (wwr_west).
  > - [9] : Float
  > Window-to-wall ratio for the north-facing facade (wwr_north).
  > Returns
  > Sketchup::Group
  > A SketchUp group entity representing the generated building, containing all faces (walls, windows, roof, and floor) organized within the model's entities collection. The group is tagged with a custom attribute indicating it is an 'optimizer' type 'building'.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_triangle_building"></a>`self.generate_triangle_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function
  > Generates a parametric triangular building mass with multiple floors, rotated by a specified angle, and adds it to the active SketchUp model. Each floor is constructed with defined wall dimensions and window-to-wall ratios (WWRs) for each facade.
  > Parameters
  > params : Array<Numeric>
  > An array containing the following parameters in order:
  > - [1] l1 : Numeric
  > Length of the base side of the triangular footprint (in meters).
  > - [2] l2 : Numeric
  > Length of the height side of the triangular footprint (in meters).
  > - [3] n : Numeric
  > Number of floors; will be rounded to the nearest integer.
  > - [4] h : Numeric
  > Height of each floor (in meters).
  > - [5] t : Numeric
  > Rotation angle around the Z-axis (in degrees).
  > - [6] wwr_east : Numeric
  > Window-to-wall ratio for the east-facing facade (0.0 to 1.0).
  > - [7] wwr_south : Numeric
  > Window-to-wall ratio for the south-facing facade (0.0 to 1.0).
  > - [8] wwr_west : Numeric
  > Window-to-wall ratio for the west-facing facade (0.0 to 1.0).
  > - [9] wwr_north : Numeric
  > Window-to-wall ratio for the north-facing facade (0.0 to 1.0).
  > Returns
  > Sketchup::Group
  > A group object representing the generated triangular building, containing all geometry (faces, windows) organized under a single entity. The group is tagged with a dictionary attribute indicating it is an "optimizer" type "building".

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_l_shape_building"></a>`self.generate_l_shape_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function
  > Generates an L-shaped building model in SketchUp based on provided parameters, including dimensions, number of floors, height, rotation angle, wall thickness, and window-to-wall ratios (WWRs) for each facade.
  > Parameters
  > params : Array<Numeric>
  > An array containing the following elements:
  > - params[1] : float
  > Length of the first leg of the L-shape along the x-axis (l1).
  > - params[2] : float
  > Length of the second leg of the L-shape along the y-axis (l2).
  > - params[3] : float
  > Number of floors (n), rounded to the nearest integer.
  > - params[4] : float
  > Height of each floor (h) in meters.
  > - params[5] : float
  > Rotation angle (t) in degrees around the z-axis.
  > - params[6] : float
  > Window-to-wall ratio (WWR) for the east-facing walls.
  > - params[7] : float
  > Window-to-wall ratio (WWR) for the south-facing walls.
  > - params[8] : float
  > Window-to-wall ratio (WWR) for the west-facing walls.
  > - params[9] : float
  > Window-to-wall ratio (WWR) for the north-facing walls.
  > Returns
  > Sketchup::Group
  > A SketchUp group object representing the generated L-shaped building, with faces for each floor level and appropriate WWR-applied facades. The group is tagged with a custom attribute indicating it is an 'building' created by the 'optimizer'.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_spill_shape_building"></a>`self.generate_spill_shape_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Generates a 3D building geometry with multiple levels (spill shape) based on given parameters, including dimensions, number of floors, rotation angle, and window-to-wall ratios (WWR) for each facade direction. The building is constructed using SketchUp's entity system within a grouped component.
  > Parameters:
  > params : Array<Numeric>
  > An array containing the following elements:
  > - [0]: Unused parameter (index 0).
  > - [1] (l1): Length of the building in the x-direction (in meters).
  > - [2] (l2): Length of the building in the y-direction (in meters).
  > - [3] (n): Number of stories/floors (will be rounded to nearest integer).
  > - [4] (h): Height of each floor (in meters).
  > - [5] (t): Rotation angle around the z-axis (in degrees).
  > - [6] (wwr_east): Window-to-wall ratio for the east-facing facades.
  > - [7] (wwr_south): Window-to-wall ratio for the south-facing facades.
  > - [8] (wwr_west): Window-to-wall ratio for the west-facing facades.
  > - [9] (wwr_north): Window-to-wall ratio for the north-facing facades.
  > Returns:
  > Sketchup::Group
  > A SketchUp group object representing the generated building, containing all faces (including bottom, top, and vertical walls with optional windows), transformed according to the specified rotation. The group is tagged with a custom attribute indicating it is an "optimizer" type "building".

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_paper_shape_building"></a>`self.generate_paper_shape_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Generates a 3D building model with a paper-like shape using specified parameters, creating multiple floor segments and applying structural details via repeated component addition. The building is organized within a group entity and assigned a custom attribute for identification.
  > Parameters:
  > params : Array<Numeric>
  > An array of numeric values representing dimensional parameters for the building components.
  > Expected to contain at least 9 elements:
  > - params[1] : Width (w1) of the first building segment.
  > - params[2] : Common width (w3) used across all floor spills.
  > - params[3] : Depth dimension (d21) for the second floor spill.
  > - params[4] : Depth dimension (d31) for the third floor spill.
  > - params[5] : Depth dimension (d41) for the fourth floor spill.
  > - params[6] : Inner depth offset (d22) for the second floor spill.
  > - params[7] : Inner depth offset (d32) for the third floor spill.
  > - params[8] : Inner depth offset (d42) for the fourth floor spill.
  > Note: d11 and d12 are hardcoded as 40 and 32 respectively.
  > Returns:
  > Sketchup::Group
  > A group entity containing the generated building geometry, including all floor spill components.
  > The group is tagged with a dictionary attribute under MoosasConstant::KEY_DICTIONARY
  > with key "optimizer" set to "building" for later reference or processing.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-add_single_floor_spill"></a>`self.add_single_floor_spill`
- **Type:** Class Method
- **Parameters:** entities, il1, il2, il3, il4, il5, h1, h2, y_offset, with_window
- **Comments:**
  > Function:
  > Creates a single floor slab with surrounding faces and windows in a 3D modeling environment,
  > typically used in building geometry generation. The method defines a horizontal floor/ceiling
  > slab at two heights (h1 and h2), constructs the perimeter faces between them, and applies
  > window-to-wall ratios (WWRs) on each vertical face based on orientation. Optional window
  > insertion is supported via a flag.
  > Parameters:
  > entities : Sketchup::Entities
  > The entities collection to which the geometry will be added.
  > il1 : Numeric
  > Length value for a segment along the x-axis (in model units), converted to meters.
  > il2 : Numeric
  > Length value for a segment along the y-axis (in model units), converted to meters.
  > il3 : Numeric
  > Length value defining an intermediate x-axis dimension (in model units), converted to meters.
  > il4 : Numeric
  > Length value defining an intermediate y-axis dimension (in model units), converted to meters.
  > il5 : Numeric
  > Length value extending further along the x-axis (in model units), converted to meters.
  > h1 : Numeric
  > Bottom height of the floor slab (in model units), converted to meters.
  > h2 : Numeric
  > Top height of the floor slab (in model units), converted to meters.
  > y_offset : Numeric, optional
  > Vertical offset along the y-axis for positioning the entire structure (default is 0).
  > with_window : Boolean, optional
  > Flag indicating whether windows should be generated based on WWR values (default is true).
  > Returns:
  > Array containing:
  > - The bottom face (Sketchup::Face) created at height h1.
  > - Eight pairs of vertical faces and their corresponding window groups or faces,
  > resulting from `generate_face_wwr` calls for each wall segment.
  > - The top face (Sketchup::Face) created at height h2.
  > Note: The exact return structure depends on the implementation of `generate_face_wwr`,
  > but generally returns face/window components for each wall section.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_face_wwr"></a>`self.generate_face_wwr`
- **Type:** Class Method
- **Parameters:** entities, pts, wwr, with_window
- **Comments:**
  > Function
  > Generates a wall face with an optional window opening on it, based on given points and a window-to-wall ratio (WWR).
  > Parameters
  > entities : Sketchup::Entities
  > The entities collection to which the generated face(s) will be added.
  > pts : Array<Geom::Point3d>
  > An array of four 3D points defining the rectangular boundary of the wall face in counter-clockwise order.
  > wwr : Float
  > Window-to-wall ratio (between 0 and 1), representing the proportion of the window area relative to the total wall area.
  > with_window : Boolean, optional
  > If true (default), a window face is created within the wall; if false, no window is created.
  > Returns
  > Array<Sketchup::Face, Sketchup::Face or nil>
  > A two-element array where the first element is the wall face, and the second element is the window face if `with_window` is true,
  > or nil if `with_window` is false.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_thu_env_building"></a>`self.generate_thu_env_building`
- **Type:** Class Method
- **Parameters:** ls
- **Comments:**
  > Function:
  > Generates a 3D building structure in SketchUp using the provided list of floor parameters, where each floor is created with specific geometric attributes and stacked vertically.
  > Parameters:
  > ls : Array<Numeric>
  > A list of numeric values representing the length or size parameter for each floor level. Each value influences the dimensions of the corresponding floor in the generated building.
  > Returns:
  > Group
  > A SketchUp group entity that contains all the geometry of the generated multi-floor building. The group is tagged with a custom attribute 'optimizer' under the MoosasConstant::KEY_DICTIONARY namespace, with a unique identifier prefixed by 'thu_env_building'.

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-generate_xuduo_building"></a>`self.generate_xuduo_building`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > """
  > Function
  > generate_xuduo_building
  > Generates a 3D building model in SketchUp with variable geometric configurations based on input parameters. The building is constructed floor by floor, with each floor potentially having one of four distinct shape types (rectangular or L-shaped extensions on x/y axes). Window-to-wall ratios (WWRs) are applied to façades, and special vertical setbacks or stepped volumes are introduced based on height and offset rules.
  > Parameters
  > params : Array<Numeric>
  > An array of 10 numeric parameters used to define the building geometry:
  > - params[0] : Base width (w) of the building (in meters).
  > - params[1] : Multiplier for extension 'a' along x-axis (a = w * params[1]).
  > - params[2] : Multiplier for extension 'b' along y-axis (b = w * params[2]).
  > - params[3] : Rate of vertical transition space (c_r), used to calculate additional setback height.
  > - params[4] : Multiplier for offset 'x' along x-axis (x = w * params[4]).
  > - params[5] : Multiplier for offset 'y' along y-axis (y = w * params[5]).
  > - params[6] : Ratio determining starting floor for vertical transformation (z_r).
  > - params[7] : Window-to-wall ratio (WWR) for the south façade.
  > - params[8] : Window-to-wall ratio (WWR) for the west façade.
  > - params[9] : Window-to-wall ratio (WWR) for the east façade.
  > Note: WWR for the north façade is fixed at 0.2.
  > Returns
  > nil
  > This method does not return a value. It modifies the active SketchUp model by adding a group entity representing the generated building, with faces for floors, walls, and optional window openings based on WWR settings.
  > """

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-test_xuduo"></a>`self.test_xuduo`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > test_xuduo : method of class object
  > Generates a random set of parameters and uses them to create a building
  > via the MoosasShapeGenerator for testing purposes. Outputs the generated
  > parameters to stdout.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > Object
  > Returns the result of `MoosasShapeGenerator.generate_xuduo_building(params)`,
  > which is typically a generated building object or structure, though the exact
  > return type depends on the implementation of the generator method.
  > """

---

###### <a id="moosasshapegenerator-rb-class-moosasshapegenerator-method-self-test"></a>`self.test`
- **Type:** Class Method
- **Parameters:** type
- **Comments:**
  > Function:
  > Test method that generates a parametric building using predefined parameters with an optional type specifier.
  > Parameters:
  > type : int, optional
  > The type identifier for the building configuration (default is 0).
  > Returns:
  > object
  > The generated parametric building object returned by `generate_parametric_building`.

---


---


---

## <a id="moosassky-rb"></a>MoosasSky.rb

### Classes

#### <a id="moosassky-rb-class-moosasciesky"></a>Class: `MoosasCIESky`

| Method | Type | Parameters |
|--------|------|------------|
| `initialize` | Instance Method | skytype, uni_diff |
| `gen_sun` | Instance Method | lat, lng, datetime |
| `gen_sky_from_date` | Instance Method | datetime |
| `gen_sky` | Instance Method | None |

##### Method Details

###### <a id="moosassky-rb-class-moosasciesky-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** skytype, uni_diff
- **Comments:**
  > Function:
  > Initialize the object with sky type and diffuse light intensity, while setting up geographic coordinates and calculating effective diffuse illumination.
  > Parameters:
  > skytype : str
  > The type of sky condition, used to define the illumination model.
  > uni_diff : int or float, optional
  > Uniform diffuse light intensity in lumens (default is 15000). This value is normalized by dividing by 179 to compute visual efficacy.
  > Returns:
  > None
  > This constructor does not return a value. It initializes instance variables including latitude, longitude, sky type, and normalized diffuse light efficacy.
  > 更新经纬度数据
  > datetime格式（来自输入：mm-dd-hr:min）"01-20-14:00"
  > 转换为0=>month 1=>day 2=>hr

---

###### <a id="moosassky-rb-class-moosasciesky-method-gen_sun"></a>`gen_sun`
- **Type:** Instance Method
- **Parameters:** lat, lng, datetime
- **Comments:**
  > Function:
  > Calculate solar position and related parameters for a given location and datetime.
  > Parameters:
  > lat : float
  > Latitude of the location in degrees. Positive values indicate northern hemisphere.
  > lng : float
  > Longitude of the location in degrees. Positive values indicate eastern longitude.
  > datetime : DateTime or String
  > Date and time object or string representation in format 'YYYY-MM-DD HH:MM:SS'.
  > Returns:
  > tc : float
  > Solar noon time in hours (local solar time), representing when the sun reaches its highest point.
  > Note: The function computes several intermediate values including day of year (n), solar declination angle (asol),
  > solar altitude at noon (hm), and day length (ts), but only returns the solar noon time (tc).

---

###### <a id="moosassky-rb-class-moosasciesky-method-gen_sky_from_date"></a>`gen_sky_from_date`
- **Type:** Instance Method
- **Parameters:** datetime
- **Comments:**
  > Function:
  > Generate a Radiance sky description string based on a given date and time, adjusted for longitude to determine the correct hour angle. The method constructs a sky simulation command using the gensky tool, incorporating location parameters (latitude and longitude), sky type, and optional diffuse brightness. It also appends standard glow and source elements for sky and ground.
  > Parameters:
  > datetime : Array[String]
  > A list containing date and time components in the format [year, month, day, hour], where each element is a string representation of the respective value.
  > @lng : String or Numeric
  > Longitude of the site in degrees (instance variable), used to adjust the local solar time relative to Greenwich Mean Time.
  > @sky_type : String
  > Type of sky model to generate; valid options include "-c" for cloudy sky, which may trigger inclusion of diffuse irradiance.
  > @lat : String or Numeric
  > Latitude of the site in degrees (instance variable), used as input for the gensky command.
  > @diff : String or Numeric, optional
  > Diffuse horizontal irradiance value (instance variable), included only if sky_type is "-c".
  > Returns:
  > sky_str : String
  > A multiline string representing a Radiance scene file with:
  > - A '!gensky' command line configured with date, time, location, and sky conditions.
  > - Glow and source material definitions for sky and ground appearance.
  > The output can be used directly as input for Radiance-based lighting simulations.

---

###### <a id="moosassky-rb-class-moosasciesky-method-gen_sky"></a>`gen_sky`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function
  > Generate a Radiance-formatted sky description string based on Perez all-weather model parameters and geometric attributes. The method constructs a complete sky definition including glow sources, sky, ground, and directional light components using instance variables for solar position and sky type.
  > Parameters
  > None
  > Returns
  > str
  > A multiline string formatted for Radiance simulation, defining the sky and ground components. Includes:
  > - A '!gensky' command line with altitude, azimuth, and sky type.
  > - Optional diffuse horizontal irradiance component if sky type is overcast ('-c').
  > - Glow and source definitions for sky, ground, and directional lighting in Radiance input format.
  > The returned string can be used directly as part of a Radiance scene file or input to rtrace for daylight simulations.

---

#### <a id="moosassky-rb-class-moosascumsky"></a>Class: `MoosasCumSky`

| Method | Type | Parameters |
|--------|------|------------|
| `get_cum_sky` | Instance Method | normal, cum_sky_value |
| `initialize` | Instance Method | sid |

##### Method Details

###### <a id="moosassky-rb-class-moosascumsky-method-get_cum_sky"></a>`get_cum_sky`
- **Type:** Instance Method
- **Parameters:** normal, cum_sky_value
- **Comments:**
  > Function
  > Computes the cumulative sky contribution for a given surface normal direction.
  > This method calculates the weighted sky vectors from a predefined set of sky patches that are oriented toward the given normal vector. Only sky patches with a positive dot product relative to the normal are included, and their contributions are scaled by the corresponding cumulative sky values and the cosine of the angle between the normal and sky vector.
  > Parameters
  > normal : Geom::Vector3d
  > The surface normal vector used to determine visible sky patches.
  > Must be a unit vector or normalized 3D geometric vector.
  > cum_sky_value : Array<Float>, optional
  > An array of cumulative sky values corresponding to each sky patch (default is @m_CumSky).
  > Length must match the number of sky patches (145 elements expected, indexed 0..144).
  > Returns
  > Array<Array<Geom::Vector3d, Float>>
  > A list of pairs, each containing:
  > - A sky vector (Geom::Vector3d) representing the direction of a sky patch.
  > - A weighted value (Float) equal to the product of the cumulative sky value and the dot product,
  > rounded to two decimal places.
  > Only includes entries where the dot product between the normal and sky vector is positive.

---

###### <a id="moosassky-rb-class-moosascumsky-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** sid
- **Comments:**
  > Function
  > Initializes the sky model by loading solar position data and cumulative irradiance values for a given station ID.
  > The method reads sun position coordinates (x, y, z) from a CSV file and computes annual, summer, and winter cumulative
  > sky irradiance values from another CSV file specific to the station. Data is stored in instance variables for later use.
  > Error handling is implemented to log exceptions and print error messages if file loading fails.
  > Parameters
  > sid : String or Integer
  > The station identifier used to locate the corresponding cumsky data file (`cumsky_{sid}.csv`).
  > This determines which weather station's solar data will be loaded into the model.
  > Returns
  > None
  > This constructor does not return a value. It initializes instance variables including:
  > - `@m_CumSky`: Annual cumulative irradiance per sky patch (in kWh/m²)
  > - `@summer_CumSky`: Summer season cumulative irradiance per sky patch
  > - `@winter_CumSky`: Winter season cumulative irradiance per sky patch
  > - `@m_ptx`, `@m_pty`, `@m_ptz`: Arrays of 3D sun position coordinates
  > Any file reading errors are caught and logged, with an error message printed to stdout.
  > 加载天空模型数据

---


---


---

## <a id="moosassolar-rb"></a>MoosasSolar.rb

### Classes

#### <a id="moosassolar-rb-class-moosassolar"></a>Class: `MoosasSolar`

| Method | Type | Parameters |
|--------|------|------------|
| `self.reset` | Class Method | None |
| `self.update_day_sun_info` | Class Method | n, lat, ele |
| `self.calculate_qsolar_in_time` | Class Method | lat, n, h |
| `self.calculate_radianc_in_time` | Class Method | lat, n, h |
| `self.calculate_qsolar_on_face` | Class Method | nx, ny, nz, sun |

##### Method Details

###### <a id="moosassolar-rb-class-moosassolar-method-self-reset"></a>`self.reset`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Resets all class variables to their initial zero values. This method is typically used to clear previously calculated solar position and daylight-related data.
  > Parameters:
  > None
  > Returns:
  > None

---

###### <a id="moosassolar-rb-class-moosassolar-method-self-update_day_sun_info"></a>`self.update_day_sun_info`
- **Type:** Class Method
- **Parameters:** n, lat, ele
- **Comments:**
  > Function
  > Updates the solar information for a given day, including day length, sunrise and sunset times,
  > solar constant correction (extraterrestrial irradiance), and atmospheric transmittance coefficients,
  > based on day of year, latitude, and elevation.
  > Parameters
  > n : Integer
  > The day of the year (1-365 or 1-366 for leap years), used to calculate solar declination
  > and day angle for extraterrestrial radiation adjustments.
  > lat : Float
  > The latitude of the location in degrees (positive for northern hemisphere,
  > negative for southern hemisphere), used to compute day length and solar angles.
  > ele : Float
  > The elevation above sea level in meters. Internally converted to kilometers;
  > used to adjust atmospheric transmittance coefficients (a0, a1, k).
  > Returns
  > None
  > This method updates several instance variables but does not return a value:
  > - @declination: Solar declination in degrees.
  > - @dayLength: Length of the daylight period in hours.
  > - @sunrise: Estimated hour of sunrise (rounded up to nearest hour).
  > - @sunset: Estimated hour of sunset (rounded down to nearest hour).
  > - @gon: Extraterrestrial irradiance (corrected for Earth-Sun distance).
  > - @a0, @a1, @k: Atmospheric transmittance coefficients dependent on elevation.

---

###### <a id="moosassolar-rb-class-moosassolar-method-self-calculate_qsolar_in_time"></a>`self.calculate_qsolar_in_time`
- **Type:** Class Method
- **Parameters:** lat, n, h
- **Comments:**
  > Function
  > Calculate the solar radiation intensity (direct and diffuse) for a given hour of the day.
  > This method computes the x, y, z components of the solar vector and the global solar irradiance 'g'
  > based on latitude, day of year, and hour of day. If the hour is outside sunrise/sunset times,
  > all values are set to zero. Otherwise, solar geometry (hour angle, solar altitude, and azimuth)
  > is calculated, followed by correction factors and total solar irradiance.
  > Parameters
  > lat : Float
  > Latitude of the location in radians.
  > n : Integer
  > Day of the year (1 <= n <= 365 or 366), used to determine solar declination (@declination should be precomputed).
  > h : Float
  > Hour of the day (in 24-hour format, e.g., 9.5 for 9:30 AM). Must be between 0 and 24.
  > Returns
  > sun : Hash
  > A hash containing the following keys:
  > - "x" : Float, x-component of solar direction vector (east-west, positive west).
  > - "y" : Float, y-component of solar direction vector (north-south, positive south).
  > - "z" : Float, z-component (vertical component, sine of solar altitude).
  > - "g" : Float, estimated global solar irradiance (combination of direct and diffuse radiation),
  > calculated using empirical coefficients @a0, @a1, @k, and @gon.
  > Values are set to 0 if the time is before sunrise or after sunset.

---

###### <a id="moosassolar-rb-class-moosassolar-method-self-calculate_radianc_in_time"></a>`self.calculate_radianc_in_time`
- **Type:** Class Method
- **Parameters:** lat, n, h
- **Comments:**
  > Function
  > Calculates solar radiation parameters at a given time based on latitude, day of year, and hour of day.
  > This method computes solar altitude, azimuth, and various radiation components (direct horizontal, diffuse horizontal, extraterrestrial radiation) depending on whether the specified hour is within sunrise and sunset times.
  > Parameters
  > lat : Float
  > Latitude of the location in radians.
  > n : Integer
  > Day of the year (1 <= n <= 365 or 366 for leap years).
  > h : Float
  > Hour of the day (in 24-hour format, e.g., 12.5 for 12:30 PM). Must be between 0 and 24.
  > Returns
  > Hash
  > A dictionary containing the following keys:
  > - "alt" (Float): Solar altitude angle in radians.
  > - "az" (Float): Solar azimuth angle in radians.
  > - "ibh" (Float): Beam horizontal irradiance.
  > - "idh" (Float): Diffuse horizontal irradiance.
  > - "e0" (Float): Extraterrestrial radiation.
  > If the hour `h` is outside sunrise/sunset times, all values are set to 0.

---

###### <a id="moosassolar-rb-class-moosassolar-method-self-calculate_qsolar_on_face"></a>`self.calculate_qsolar_on_face`
- **Type:** Class Method
- **Parameters:** nx, ny, nz, sun
- **Comments:**
  > Function:
  > Calculates the solar radiation incident on a surface face based on surface normal and sun direction.
  > Parameters:
  > nx : Float
  > The x-component of the unit normal vector of the surface face.
  > ny : Float
  > The y-component of the unit normal vector of the surface face.
  > nz : Float
  > The z-component of the unit normal vector of the surface face.
  > sun : Hash
  > A hash containing solar vector components and irradiance:
  > - "x": x-component of the solar direction vector.
  > - "y": y-component of the solar direction vector.
  > - "z": z-component of the solar direction vector.
  > - "g": global solar irradiance (W/m²).
  > Returns:
  > Float
  > The effective solar radiation (in W/m²) incident on the surface face.
  > Returns 0 if the sun is below the horizon (sun["g"] == 0) or if the angle between the sun and the surface normal is greater than 90 degrees (cos < 0).
  > Otherwise, returns the projected irradiance using the cosine of the incidence angle multiplied by half the global irradiance.

---


---


---

## <a id="moosasstandard-rb"></a>MoosasStandard.rb

### Classes

#### <a id="moosasstandard-rb-class-moosasstandard"></a>Class: `MoosasStandard`

| Method | Type | Parameters |
|--------|------|------------|
| `self.load_building_template` | Class Method | None |
| `self.search_template` | Class Method | str_list |

##### Method Details

###### <a id="moosasstandard-rb-class-moosasstandard-method-self-load_building_template"></a>`self.load_building_template`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Loads building template data from a CSV file and organizes it into a global hash structure.
  > Parameters
  > None
  > This is a class method with no parameters. It reads data from a fixed CSV file located at
  > '../db/building_template.csv' relative to the current file's directory.
  > Returns
  > Hash or nil
  > Returns the global variable `$template` as a nested hash where:
  > - Each key is a string formed by joining values from columns not prefixed with 'zone_' (using '_').
  > - The corresponding value is another hash mapping 'zone_'-prefixed column names to their respective row values.
  > If an error occurs during file reading, the method logs the exception and returns nil implicitly after printing an error message.
  > """

---

###### <a id="moosasstandard-rb-class-moosasstandard-method-self-search_template"></a>`self.search_template`
- **Type:** Class Method
- **Parameters:** str_list
- **Comments:**
  > Function:
  > Searches for template names that match all given hints from a global template dictionary.
  > Parameters:
  > str_list : Array of strings
  > A list of string hints used to filter template names. A template name must include each hint
  > substring to be included in the final result.
  > Returns:
  > Array of strings or nil
  > Returns an array of template names (strings) that contain all the provided hints as substrings.
  > If at any point no templates match the current hint, returns nil. The search is case-sensitive
  > and based on substring inclusion.

---


---


---

## <a id="moosassunhour-rb"></a>MoosasSunhour.rb

### Classes

#### <a id="moosassunhour-rb-class-moosassunhour"></a>Class: `MoosasSunHour`

| Method | Type | Parameters |
|--------|------|------------|
| `self.sunhour_analyse_grids` | Class Method | params |
| `self.sunhour_analyse_grids_params` | Class Method | parameters_string, grids |

##### Method Details

###### <a id="moosassunhour-rb-class-moosassunhour-method-self-sunhour_analyse_grids"></a>`self.sunhour_analyse_grids`
- **Type:** Class Method
- **Parameters:** params
- **Comments:**
  > Function:
  > Performs solar hour analysis on selected grid entities within a SketchUp model. If no grids are selected, attempts to automatically retrieve or fit grids. The analysis evaluates sunlight exposure over specified time periods and configures visual output based on sun exposure conditions.
  > Parameters:
  > params : String, optional
  > A string containing space-separated parameters that define the analysis settings, such as date ranges, time intervals, and display options. Default value is "default 1 21 12 21 12 1 1 7 00 18 00 t t t t t t t 1 f f".
  > Returns:
  > nil
  > This method does not return a value. It performs operations within the SketchUp model environment and modifies grid entities based on solar exposure analysis.

---

###### <a id="moosassunhour-rb-class-moosassunhour-method-self-sunhour_analyse_grids_params"></a>`self.sunhour_analyse_grids_params`
- **Type:** Class Method
- **Parameters:** parameters_string, grids
- **Comments:**
  > Function
  > Performs a solar insolation (sunlight hour) analysis on specified grids within a SketchUp model, calculating total, minimum, and maximum sunlight exposure over defined time periods. The method processes input parameters to configure the simulation, including date ranges, time intervals, weekdays, and temporal resolution. It temporarily hides grid geometry to prevent shadow interference during ray testing, computes sun exposure using ray tracing against the sun's position, stores results in grid attributes, updates visual representation, and outputs statistical summaries.
  > Parameters
  > parameters_string : str
  > A space-separated string containing configuration parameters for the analysis. Expected format includes:
  > - Action name (ignored in current implementation)
  > - Number of date periods (integer)
  > - For each date period: start day, start month, end day, end month (integers)
  > - Number of time types (integer)
  > - For each type: number of time periods, followed by start hour, start minute, end hour, end minute for each period
  > - For each type: seven boolean flags ('t' or not) indicating which weekdays to include
  > - Time step granularity in hours (float)
  > - Flag indicating whether to compute minima ('t' for true)
  > - Flag indicating whether to compute maxima ('t' for true)
  > grids : Array<Sketchup::Entity>
  > An array of SketchUp entities representing analysis grids. Each grid must have an attribute dictionary named "grid" containing:
  > - 'nodes': 2D array of 3D points defining the grid layout
  > - 'is_surface': boolean indicating if the grid lies on a surface
  > - 'norm': normal vector of the grid plane
  > - Optionally, 'id': unique identifier; assigned automatically if missing
  > Returns
  > None
  > This method does not return a value. Instead, it modifies the model state by:
  > - Storing sun hour results in each grid's attribute dictionary under 'results'
  > - Setting metadata such as 'valueRange', 'old_grid', and 'type'
  > - Updating the visual coloration of grids based on results
  > - Displaying summary statistics and rendering a scale panel
  > - Showing progress via the status bar and potential error messages via UI dialogs

---


---


---

## <a id="moosasui-rb"></a>MoosasUI.rb

### Global Methods Index
| Method | Link |
|--------|------|
| `self.create_contexual_menus` | [View Details](#moosasui-rb-global-self-create_contexual_menus) |
| `self.create_menus` | [View Details](#moosasui-rb-global-self-create_menus) |
| `self.create_toolbars` | [View Details](#moosasui-rb-global-self-create_toolbars) |

---

### Global Methods Details

#### <a id="moosasui-rb-global-self-create_contexual_menus"></a>`self.create_contexual_menus`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Creates a contextual (right-click) menu in the UI if it has not already been created.
  > The menu contains submenu items for marking faces with different materials/categories
  > loaded from MoosasRender. A separator is added before the submenu to distinguish it
  > from other context menu items.
  > Parameters:
  > None
  > Returns:
  > nil
  > This method does not return a value. Its primary effect is the side effect of modifying
  > the application's context menu by adding a submenu with dynamic entries based on
  > material categories.

---

#### <a id="moosasui-rb-global-self-create_menus"></a>`self.create_menus`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Creates a custom plugin menu interface in the application UI based on the current language setting.
  > The method adds a main menu under 'PlugIns' with localized submenu items for launching Moosas features,
  > including opening the main interface and showing the toolbar. Additional functionality may be added
  > in the future through commented-out menu items related to solar radiation, daylight analysis,
  > and urban data integration.
  > Parameters:
  > None
  > Returns:
  > None
  > Notes:
  > This is a class method that ensures the menu is created only once via the `@menu_created` flag.
  > The menu structure and item labels are determined by the global `$language` variable, supporting
  > at least 'Chinese' and other (presumably English) locales. Some advanced features are currently
  > disabled by being commented out, such as solar analysis, daylight simulation, and urban environment
  > data loading tools. The method interacts with SketchUp's UI system via the `UI.menu` interface
  > and references external modules like `MoosasWebDialog`, `MoosasRadiance`, `MoosasSunHour`, etc.

---

#### <a id="moosasui-rb-global-self-create_toolbars"></a>`self.create_toolbars`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Creates and displays a toolbar interface for the Moosas plugin in SketchUp, with language-specific tooltips and functionality for various modeling, analysis, and visualization tools. The toolbar includes commands for opening the UI, model transformation, environmental analyses (ventilation, CFD, daylight, etc.), space navigation, and face visualization.
  > Parameters
  > None
  > Returns
  > None
  > Initializes and shows a UI toolbar with multiple command items; assigns the created toolbar to the global `@TOOLBAR` variable and sets initial state for `$space_select_index`.

---


---

## <a id="moosasurban-rb"></a>MoosasUrban.rb

### Global Methods Index
| Method | Link |
|--------|------|
| `self.load_osm_building_from_json` | [View Details](#moosasurban-rb-global-self-load_osm_building_from_json) |
| `self.load_osm_building` | [View Details](#moosasurban-rb-global-self-load_osm_building) |
| `self.analysis_single_point_svf` | [View Details](#moosasurban-rb-global-self-analysis_single_point_svf) |
| `self.analysis_urban_svf` | [View Details](#moosasurban-rb-global-self-analysis_urban_svf) |
| `self.get_svf_color` | [View Details](#moosasurban-rb-global-self-get_svf_color) |
| `self.load_urban_svf_data` | [View Details](#moosasurban-rb-global-self-load_urban_svf_data) |

---

### Global Methods Details

#### <a id="moosasurban-rb-global-self-load_osm_building_from_json"></a>`self.load_osm_building_from_json`
- **Type:** Class Method
- **Parameters:** json_string
- **Comments:**
  > Function:
  > Load OSM building data from a JSON string and create 3D building models in SketchUp.
  > The method parses geographic building features, calculates their local Cartesian coordinates
  > relative to a central reference point, and generates extruded faces (buildings) in the SketchUp model.
  > Parameters:
  > json_string : str
  > A JSON-formatted string containing OSM building data, expected to have a structure with
  > "features" array, each containing geometry (coordinates) and properties (address, Name, Floor).
  > Returns:
  > None
  > This method does not return a value. It directly modifies the SketchUp model by adding 3D buildings.
  > If parsing fails or no features are found, the method returns early or shows an error message.

---

#### <a id="moosasurban-rb-global-self-load_osm_building"></a>`self.load_osm_building`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Load an OSM (OpenStreetMap) building data file through a user interface and process it from JSON format.
  > This method opens a file selection dialog to allow the user to select a JSON file, reads its content,
  > strips whitespace and surrounding brackets, then passes the cleaned JSON string to another method for processing.
  > If an error occurs during file reading or processing, it logs the exception and displays an error message.
  > Parameters:
  > None
  > Returns:
  > nil : This method does not return a value. It performs side effects such as UI interaction, file reading,
  > and calling other methods to process OSM building data.

---

#### <a id="moosasurban-rb-global-self-analysis_single_point_svf"></a>`self.analysis_single_point_svf`
- **Type:** Class Method
- **Parameters:** model, point
- **Comments:**
  > Function:
  > Calculates the Sky View Factor (SVF) at a single point in a 3D model by analyzing visibility in all horizontal directions.
  > The SVF represents the fraction of the visible sky from the given point, considering surrounding obstacles such as buildings.
  > Parameters:
  > model : Sketchup::Model
  > The 3D model used for ray testing to determine intersection with geometry.
  > point : Geom::Point3d
  > The 3D point at which the sky view factor is calculated.
  > Returns:
  > Float
  > The computed sky view factor (SVF) value between 0.0 and 1.0, where 1.0 indicates full visibility to the sky and lower values indicate partial obstruction.

---

#### <a id="moosasurban-rb-global-self-analysis_urban_svf"></a>`self.analysis_urban_svf`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Analyzes the Sky View Factor (SVF) of urban geometry within a SketchUp model by generating a grid of sample points and calculating SVF at each point.
  > The method supports analyzing either the entire model or a selected subset, creates a visual representation of results using colored faces, and outputs statistical SVF data.
  > Parameters:
  > None : This is a class method with no input parameters. It interacts with the active SketchUp model, user input dialogs, and selection state.
  > Returns:
  > nil : The method does not return a value. It performs operations such as ray testing, SVF computation, and drawing colored grid faces in the SketchUp model.

---

#### <a id="moosasurban-rb-global-self-get_svf_color"></a>`self.get_svf_color`
- **Type:** Class Method
- **Parameters:** svf
- **Comments:**
  > """
  > Function
  > Calculate a color based on the given SVF (Sky View Factor) value using linear color blending.
  > Parameters
  > svf : float
  > The Sky View Factor value, expected to be in the range [0.0, 1.0].
  > This value determines how much of the visible sky is perceived from a point.
  > Returns
  > Color
  > A blended color based on the SVF value:
  > - For svf > 0.5: blends from yellow to red as svf increases from 0.5 to 1.0.
  > - For svf <= 0.5: blends from red to blue as svf decreases from 0.5 to 0.0.
  > """

---

#### <a id="moosasurban-rb-global-self-load_urban_svf_data"></a>`self.load_urban_svf_data`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Load urban sky view factor (SVF) data from a JSON file and visualize it in the SketchUp model.
  > This method opens a file dialog for the user to select a JSON file containing urban building
  > geometries and grid-based SVF values. It parses the data, converts geographic coordinates to
  > Cartesian coordinates relative to Beijing's center, creates 3D building models, and visualizes
  > SVF grids with color-coded materials based on SVF values.
  > Parameters
  > None
  > This is a class method that takes no arguments. It interacts with the user via a file open
  > dialog to select the input JSON file.
  > Returns
  > None
  > The method does not return any value. It modifies the active SketchUp model by adding:
  > - A group of 3D building geometries extruded based on floor count (converted to height).
  > - A group of ground-level grid faces colored according to their SVF values.
  > Progress and statistics (count of buildings/grids, min/max/average SVF) are printed to console.

---


---

## <a id="moosasutils-rb"></a>MoosasUtils.rb

### Classes

#### <a id="moosasutils-rb-class-moosasutils"></a>Class: `MoosasUtils`

| Method | Type | Parameters |
|--------|------|------------|
| `self.is_unix` | Class Method | None |
| `self.exec_python` | Class Method | pyfile, codelines, console |
| `self.rescue_log` | Class Method | e, log_to_sconsole |
| `self.log_error` | Class Method | e, log_to_sconsole |
| `self.format_error` | Class Method | e |
| `self.log` | Class Method | string |
| `self.get_path` | Class Method | None |
| `self.upload_file` | Class Method | url, filename |
| `self.download_file` | Class Method | url, filename |
| `self.get_document_dir` | Class Method | None |
| `self.get_temp_dir` | Class Method | None |
| `self.get_flat_plane` | Class Method | None |
| `self.retrive_setting_data` | Class Method | None |
| `self.backup_setting_data` | Class Method | space_id |
| `self.wait` | Class Method | file, max_waiting |
| `self.back_up_model` | Class Method | None |

##### Method Details

###### <a id="moosasutils-rb-class-moosasutils-method-self-is_unix"></a>`self.is_unix`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Determines whether the current platform is a Unix-based system.
  > Parameters:
  > None
  > Returns:
  > bool: Returns true if the current RUBY_PLATFORM matches a Unix-like system
  > (including darwin, linux, i386-cygwin, or i386-mingw32), otherwise false.
  > Note: The method uses a case-insensitive regular expression check and
  > returns true only if the match result is exactly 1, which may indicate
  > a logic issue since regex match results are typically indices or nil.

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-exec_python"></a>`self.exec_python`
- **Type:** Class Method
- **Parameters:** pyfile, codelines, console
- **Comments:**
  > Function:
  > Executes a Python script file generated from provided code lines using either python.exe or pythonw.exe,
  > captures execution status via log files, and returns success or failure based on the presence of errors.
  > Parameters:
  > pyfile : str
  > The name of the Python script file to be created and executed.
  > codelines : list of str
  > A list of Python code lines to be written into the script file. These lines are inserted inside a try block.
  > console : bool, optional
  > If true (default), uses python.exe to run the script with console output; otherwise, uses pythonw.exe
  > to run the script without a console window.
  > Returns:
  > bool
  > Returns True if the script executes without raising an exception (i.e., no error.log is created).
  > Returns False if an exception occurs during execution, indicated by the creation of error.log,
  > or if an error occurs while attempting to run the system command.

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-rescue_log"></a>`self.rescue_log`
- **Type:** Class Method
- **Parameters:** e, log_to_sconsole
- **Comments:**
  > """
  > Function
  > Handles exception logging and model operation abortion in SketchUp environment.
  > Parameters
  > e : Exception
  > The exception object to be logged.
  > log_to_sconsole : bool, optional
  > If true, logs the error message to SketchUp's Ruby console. Default is True.
  > Returns
  > None
  > This method does not return a value. It performs side effects including operation abortion and error logging.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-log_error"></a>`self.log_error`
- **Type:** Class Method
- **Parameters:** e, log_to_sconsole
- **Comments:**
  > """
  > Function
  > Logs an error message or exception to the system console or log system.
  > Parameters
  > e : Exception or String
  > The exception object or error message to be logged. If it is an Exception
  > with a backtrace, the formatted exception including stack trace will be logged.
  > Otherwise, the string representation of the error will be logged.
  > log_to_sconsole : bool, optional
  > If True (default), logs the error to the system console. This parameter
  > does not directly affect logging behavior in this method but may be used
  > in downstream `self.log` implementation to route output.
  > Returns
  > None
  > This method does not return a value. It performs a side effect by writing
  > error information to the log.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-format_error"></a>`self.format_error`
- **Type:** Class Method
- **Parameters:** e
- **Comments:**
  > Function:
  > Format an exception into a standardized error message string.
  > Parameters:
  > e : Exception
  > The exception object to be formatted. It should have `inspect` and `backtrace` methods available,
  > typically an instance of a Ruby Exception class or its descendants.
  > Returns:
  > str
  > A formatted string containing the error message and backtrace. The message includes the inspected
  > exception value and the full backtrace indented and joined with newline characters for readability.

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-log"></a>`self.log`
- **Type:** Class Method
- **Parameters:** string
- **Comments:**
  > Function:
  > Logs a given string with a timestamp to the console.
  > Parameters:
  > string : str
  > The message to be logged. It will be prefixed with the current time in ASCII format.
  > Returns:
  > None
  > This method does not return a value. It outputs the log line to standard output (console).

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-get_path"></a>`self.get_path`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Returns the parent directory path of the current file's directory.
  > Parameters
  > None
  > Returns
  > str
  > The absolute path to the parent directory of the directory containing the current file.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-upload_file"></a>`self.upload_file`
- **Type:** Class Method
- **Parameters:** url, filename
- **Comments:**
  > """
  > Function
  > Uploads the content of a local file to a specified URL using an HTTP GET request with the file data in the body.
  > Parameters
  > url : str
  > The destination URL to which the file will be uploaded. Must include the scheme (http or https).
  > filename : str
  > The path to the local file that is to be uploaded. The file is read in binary mode.
  > Returns
  > response : Net::HTTPResponse
  > The HTTP response object returned by the server after the request is made. This includes status code, headers, and body.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-download_file"></a>`self.download_file`
- **Type:** Class Method
- **Parameters:** url, filename
- **Comments:**
  > """
  > Function
  > Download a file from the specified URL and save it locally with the given filename.
  > Parameters
  > url : str
  > The URL of the file to be downloaded. Must be a valid HTTP or HTTPS address.
  > filename : str
  > The local path and name under which the downloaded file will be saved.
  > Returns
  > None
  > This method does not return a value. It saves the downloaded content directly to the specified file.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-get_document_dir"></a>`self.get_document_dir`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Get the document directory path for the application, creating it if it does not exist.
  > On Unix-like systems, the directory is created under the user's home folder as '~/Moosas/'.
  > On Windows, it retrieves the user's personal documents folder from the registry and appends 'Moosas'.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > String or nil
  > The file path to the document directory (e.g., '~/Moosas' or 'C:/Users/User/Documents/Moosas').
  > Returns nil if an exception occurs during execution.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-get_temp_dir"></a>`self.get_temp_dir`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_temp_dir : class method
  > Returns the path to a temporary directory used by the application.
  > If the directory does not exist, it is created automatically.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > str
  > The file system path to the temporary directory. On Unix-like systems,
  > this is '/tmp/Moosas/'. On Windows, it is a 'Moosas' subdirectory
  > within the system's TEMP directory.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-get_flat_plane"></a>`self.get_flat_plane`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Extracts selected faces from the active SketchUp model and projects them onto the XY plane (Z=0)
  > by creating a new group containing flattened versions of the original faces.
  > Parameters:
  > None
  > Returns:
  > nil : The method does not return any value. It modifies the model by adding a new group
  > with projected 2D faces on the XY plane.
  > Notes:
  > - Operates on the current selection in the active model.
  > - Only processes entities that are instances of Sketchup::Face.
  > - Each vertex of the selected face is projected onto the XY plane (defined by origin and Z-axis normal).
  > - A new face is created in a group using the projected 2D points.
  > - Prints each entity and a progress message for every processed face.

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-retrive_setting_data"></a>`self.retrive_setting_data`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieve and apply space settings from a JSON file associated with the current SketchUp model.
  > This method constructs a file path based on the active model's title, reads a JSON file containing
  > space-specific settings, and applies those settings to corresponding spaces in the current model.
  > If the file is not found or cannot be parsed, an error message is printed and the method returns early.
  > Parameters
  > None
  > This is a class method that takes no arguments. It operates on the currently active SketchUp model
  > and uses global variable `$current_model` to access space entities.
  > Returns
  > nil
  > The method does not return a value. On failure to read the settings file, it prints an error message
  > and returns nil. On success, it updates space settings in the model and prints the count of retrieved settings.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-backup_setting_data"></a>`self.backup_setting_data`
- **Type:** Class Method
- **Parameters:** space_id
- **Comments:**
  > Function:
  > Backs up the settings data of spaces in a SketchUp model to a JSON file. If no specific space ID is provided, it backs up settings for all spaces in the current model. If a space ID is given, only the settings for that particular space are backed up.
  > Parameters:
  > space_id : String or nil, optional
  > The unique identifier of a specific space to back up. If not provided (i.e., set to nil), settings for all spaces in the current model will be backed up.
  > Returns:
  > None
  > This method does not return any value. It writes the backup data directly to a JSON file on disk.

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-wait"></a>`self.wait`
- **Type:** Class Method
- **Parameters:** file, max_waiting
- **Comments:**
  > """
  > Function
  > Waits for a specified file to become available within a given time limit.
  > This method repeatedly checks for the existence of a file at half-second intervals
  > up to a maximum number of attempts. It prints a message each time the file is not found
  > and returns early if the file is detected before the timeout.
  > Parameters
  > file : String
  > The path to the file whose existence is being checked.
  > max_waiting : Integer, optional
  > The maximum number of half-second intervals to wait (default is 10, i.e., 5 seconds).
  > Returns
  > Boolean
  > Returns `true` if the file is found within the waiting period.
  > If the file is not found after `max_waiting` attempts, the method ends without an explicit return,
  > which results in `nil` being returned by default.
  > """

---

###### <a id="moosasutils-rb-class-moosasutils-method-self-back_up_model"></a>`self.back_up_model`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Creates a backup copy of the active SketchUp model with a timestamped filename.
  > If the model is already saved, it uses the original path and model title to construct
  > the backup filename. Otherwise, saves the backup to the user's Desktop with a default name.
  > Parameters:
  > None
  > Returns:
  > str or None: The file path of the saved backup copy if successful; None if the save operation
  > fails or an exception occurs (e.g., model has not been saved yet). Prints an error message
  > to stdout if the model cannot be backed up due to being unsaved.

---


---


---

## <a id="moosasvent-rb"></a>MoosasVent.rb

### Classes

#### <a id="moosasvent-rb-class-moosasvent"></a>Class: `MoosasVent`

| Method | Type | Parameters |
|--------|------|------------|
| `self.analysis` | Class Method | None |
| `self.calculate_ach` | Class Method | path_result |
| `self.call_vent` | Class Method | wind_speed, wind_direction, out_temp, in_temp, alpha, thermal |
| `self.run_vent_legacy` | Class Method | model, wind_speed, wind_direction, out_temp, in_temp, alpha, thermal |
| `self.visualize_path` | Class Method | path_result, airVol |
| `self.visualization` | Class Method | model, airVol |
| `self.calculate_bdh` | Class Method | model |
| `self.calculate_midpoint` | Class Method | vertices |
| `self.calculate_height` | Class Method | vertices |
| `self.pressure_input` | Class Method | wind_direction, bdh, b, g |
| `self.calculate_orientation` | Class Method | n |
| `self.draw_arrow` | Class Method | g, vel, nor |
| `self.flow_visualization` | Class Method | arrowLines, airVol |
| `self.room_visulization` | Class Method | vent |
| `self.run_auto_contamx` | Class Method | prjdict, t0, max_iteration |
| `self.calculate_rooomheat` | Class Method | model |

##### Method Details

###### <a id="moosasvent-rb-class-moosasvent-method-self-analysis"></a>`self.analysis`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > Function
  > Perform wind condition input, thermal ventilation simulation setup, and ventilation analysis
  > for a building model. This method collects user inputs for wind speed, wind direction,
  > and optional thermal ventilation parameters via UI prompts, adjusts directional values,
  > executes a ventilation simulation, calculates air changes per hour (ACH), visualizes results,
  > and outputs performance metrics.
  > Parameters
  > None :
  > This is a class method that takes no arguments. It retrieves configuration from global
  > variables (`$language`, `$current_model`) and interacts with the user through dialog boxes
  > to obtain input values.
  > Returns
  > None :
  > The method does not return a value. It performs side effects including:
  > - Displaying input dialogs to collect wind and temperature data.
  > - Executing ventilation simulations by calling external methods.
  > - Calculating and printing air change rate (ACH).
  > - Visualizing airflow paths.
  > - Printing execution time of the analysis.
  > 朝向转换角度：西向（0）、南向（90）、东向（180）、北向（270）

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_ach"></a>`self.calculate_ach`
- **Type:** Class Method
- **Parameters:** path_result
- **Comments:**
  > """
  > Function
  > calculate_ach
  > Calculates the air changes per hour (ACH) based on airflow to and from the ambient environment and the total volume of spaces in the model.
  > Parameters
  > path_result : Hash
  > A hash where keys are path identifiers and values are hashes containing flow information.
  > Each flow hash must include:
  > - 'from' (String): the source zone of the flow.
  > - 'to' (String): the destination zone of the flow.
  > - 'flow' (Numeric or String): the volumetric flow rate; positive values indicate flow out, negative values indicate flow in.
  > Returns
  > Float
  > The calculated air changes per hour (ACH), defined as the total absolute airflow (into and out of ambient) divided by the total volume of all spaces.
  > Returns 0.0 if total_volume is zero to avoid division by zero.
  > """

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-call_vent"></a>`self.call_vent`
- **Type:** Class Method
- **Parameters:** wind_speed, wind_direction, out_temp, in_temp, alpha, thermal
- **Comments:**
  > Function
  > Call ventilation simulation with given environmental conditions and thermal parameters,
  > generate necessary input files, execute the simulation process, and return parsed path results.
  > Parameters
  > wind_speed : float
  > The speed of the wind in meters per second (m/s).
  > wind_direction : float
  > The direction of the wind in degrees, where 0° is North and increases clockwise.
  > out_temp : float
  > Outdoor temperature in degrees Celsius.
  > in_temp : float
  > Initial indoor zone temperature in degrees Celsius.
  > alpha : float
  > Empirical coefficient used in wind pressure calculation.
  > thermal : bool
  > Flag indicating whether to include thermal effects (e.g., radiant heat gain) in the simulation.
  > Returns
  > dict
  > Parsed JSON object containing path result data from the ventilation simulation,
  > loaded from the generated 'path.json' file after execution.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-run_vent_legacy"></a>`self.run_vent_legacy`
- **Type:** Class Method
- **Parameters:** model, wind_speed, wind_direction, out_temp, in_temp, alpha, thermal
- **Comments:**
  > Function:
  > Executes a legacy ventilation simulation using empirical wind pressure models and external tools (XGBoost, CONTAM).
  > This method calculates airflow through building openings based on wind speed, direction, thermal conditions,
  > and geometric properties. It interfaces with Python-based XGBoost for wind pressure prediction and runs
  > airflow network simulations via afn.exe. Optionally performs thermal iteration and visualizes results.
  > Parameters:
  > model : OpenStudio::Model
  > The building energy model containing spaces, surfaces, and glazing definitions.
  > wind_speed : Float
  > Wind speed in meters per second (m/s) used to calculate dynamic pressure.
  > wind_direction : Float
  > Wind direction in degrees relative to the building's orientation (0-360).
  > out_temp : Float
  > Outdoor air temperature in degrees Celsius for thermal calculations.
  > in_temp : Float
  > Indoor air temperature in degrees Celsius for thermal buoyancy and heating calculations.
  > alpha : Float
  > Empirical exponent for height-dependent wind pressure adjustment (typically 0.2–0.5).
  > thermal : Boolean
  > Flag indicating whether to include thermal effects (buoyancy, internal heat gains) in the simulation.
  > Returns:
  > Float
  > Air changes per hour (ACH), calculated as total volumetric airflow divided by total building volume,
  > rounded to two decimal places. Represents the overall ventilation rate of the building.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-visualize_path"></a>`self.visualize_path`
- **Type:** Class Method
- **Parameters:** path_result, airVol
- **Comments:**
  > Function:
  > Visualizes airflow paths and ventilation rates in a building model based on simulation results.
  > Draws directional arrows on glazing surfaces to represent air movement and computes room-specific ventilation metrics.
  > Parameters:
  > path_result : Hash
  > A dictionary containing airflow data for glazing elements, indexed by glazing UID.
  > Each entry includes 'flow' (volume flow rate in m³/h), 'from' (source space or 'ambient'), and 'to' (destination space or 'ambient').
  > airVol : float or int
  > Scaling factor or threshold value used in flow visualization; exact usage depends on downstream `flow_visualization` method.
  > Returns:
  > None
  > This method produces visual output (e.g., 3D arrows in the model) via side effects and does not return a value.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-visualization"></a>`self.visualization`
- **Type:** Class Method
- **Parameters:** model, airVol
- **Comments:**
  > Function:
  > Generates a visualization of airflow characteristics within a building model based on air velocity data.
  > Reads air velocity values from a file, computes airflow volume per space, and creates arrow-based visual representations
  > of airflow direction and magnitude across glazing surfaces. Also calculates ventilation rates for each space.
  > Parameters:
  > model : OpenStudio::Model::Model
  > The building energy model containing spaces, surfaces, and glazings used for spatial and geometric calculations.
  > airVol : Float
  > A scaling or threshold parameter related to air volume, passed to the flow visualization function;
  > purpose may depend on downstream visualization logic.
  > Returns:
  > None
  > This method does not return a value. It produces side effects including file reading, internal data processing,
  > and triggering visualization routines that may generate graphical output or files.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_bdh"></a>`self.calculate_bdh`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > """
  > Function
  > calculate_bdh : Calculates the bounding dimensions (length, width, height) of a 3D model based on its spatial geometry.
  > Parameters
  > model : OpenStudio::Model::Model
  > The OpenStudio model object containing spaces and associated geometry from which bounding dimensions are computed.
  > It is expected to have defined spaces with floor surfaces and vertices.
  > Returns
  > Array<Float>
  > A three-element array representing the overall dimensions of the model in meters:
  > - [0]: Length (difference in X-axis: max - min)
  > - [1]: Width (difference in Y-axis: max - min)
  > - [2]: Height (difference in Z-axis: adjusted max - min, accounting for space height)
  > """

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_midpoint"></a>`self.calculate_midpoint`
- **Type:** Class Method
- **Parameters:** vertices
- **Comments:**
  > Function:
  > Calculate the midpoint (centroid) of a set of 3D vertices, converting coordinates from inches to centimeters.
  > Parameters:
  > vertices : Array<Vertex>
  > An array of vertex objects, each having a `position` attribute that returns an array-like structure
  > containing three numerical values representing x, y, z coordinates in inches.
  > Returns:
  > String
  > A comma-separated string representing the rounded midpoint coordinates (x, y, z) in centimeters.
  > The format is "x,y,z" where each coordinate is rounded to the nearest integer.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_height"></a>`self.calculate_height`
- **Type:** Class Method
- **Parameters:** vertices
- **Comments:**
  > """
  > Function
  > calculate_height
  > Calculates the height based on the Z-coordinate differences between specified vertices,
  > converts the result from inches to meters, and returns the rounded value.
  > Parameters
  > vertices : Array<Vertex>
  > An array of vertex objects, each having a `position` attribute that is an array-like
  > structure where the third element (index 2) represents the Z-coordinate in inches.
  > Returns
  > Float
  > The calculated height in meters, converted from the largest of two consecutive
  > Z-coordinate differences (between vertices[1] and vertices[0], or vertices[2] and vertices[1]),
  > rounded to two decimal places.
  > """

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-pressure_input"></a>`self.pressure_input`
- **Type:** Class Method
- **Parameters:** wind_direction, bdh, b, g
- **Comments:**
  > Function:
  > Computes normalized input parameters for pressure analysis based on wind direction, building dimensions,
  > geometric data, and orientation. The method calculates ratios of building height and depth, adjusts for
  > wind incidence angle, normalizes coordinates, and determines vertical and horizontal positions within
  > a defined domain.
  > Parameters:
  > wind_direction : float
  > The direction of the wind in degrees (0-360), used to compute the relative angle with the building orientation.
  > bdh : array_like of float
  > A 3-element array representing building depth, height, and another dimension (e.g., [depth, height, ?]).
  > Used to calculate aspect ratios.
  > b : object
  > A building-like object containing wall and face geometry information. Must have a `normal` property
  > and a `walls` collection where the first wall's vertices define a spatial domain.
  > g : object
  > A geometric face object (e.g., roof or surface) with vertices used to compute average height and horizontal
  > position. Must have a `face.vertices` collection with positional data.
  > Returns:
  > list
  > A two-element list:
  > - The first element is a comma-separated string of five normalized values:
  > db (normalized depth ratio), hb (normalized height ratio), theta (normalized wind angle),
  > height (relative vertical position), and horizon (relative horizontal position).
  > All values are rounded to two decimal places and scaled to the range [0,1], with horizon possibly flipped.
  > - The second element is the average z-coordinate (height in meters) of the vertices in `g.face.vertices`.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_orientation"></a>`self.calculate_orientation`
- **Type:** Class Method
- **Parameters:** n
- **Comments:**
  > """
  > Function
  > calculate_orientation
  > Calculates the orientation angle in degrees from a 2D vector.
  > Parameters
  > n : Array<Numeric>
  > A two-element array representing a 2D vector, where n[0] is the x-component
  > and n[1] is the y-component.
  > Returns
  > Numeric
  > The orientation angle in degrees, measured clockwise from the positive x-axis,
  > normalized to the range [0, 360). If the angle is exactly 360, it is returned as 0.
  > """

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-draw_arrow"></a>`self.draw_arrow`
- **Type:** Class Method
- **Parameters:** g, vel, nor
- **Comments:**
  > Function
  > Computes and returns the centroid of a given geometry, along with a scaled direction vector
  > based on surface normal and velocity. This method is typically used to determine an arrow's
  > position and orientation in 3D space.
  > Parameters
  > g : Sketchup::Group or Sketchup::Face
  > The geometric entity (group or face) whose transformation and vertices are used
  > to compute the centroid and orientation.
  > vel : Float
  > The magnitude (length) of the output vector. If zero, it is set to 0.01 to avoid null vectors.
  > nor : Array<Float> or Geom::Vector3d
  > A 3D vector representing the normal direction. It will be converted into a Geom::Vector3d
  > and resized to the specified velocity magnitude.
  > Returns
  > Array
  > An array containing:
  > - centroid (Geom::Point3d): The average center point of the face vertices in world coordinates.
  > - vector (Geom::Vector3d): The normalized normal vector scaled by `vel`.
  > - vel (Float): The applied velocity (vector magnitude), after correction if originally zero.
  > p nor

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-flow_visualization"></a>`self.flow_visualization`
- **Type:** Class Method
- **Parameters:** arrowLines, airVol
- **Comments:**
  > Function:
  > Generates a 3D visualization of airflow patterns on windows in a SketchUp model, using arrow glyphs to represent air velocity and direction.
  > The method creates a legend panel with a color scale based on velocity magnitude and annotates each arrow with its corresponding speed.
  > Parameters:
  > arrowLines (Array<Array>): A list of arrays, where each sub-array contains three elements:
  > - centroid (Geom::Point3d): The base point of the airflow arrow.
  > - direction_vector (Geom::Vector3d): The directional vector of the airflow.
  > - velocity (Numeric): The magnitude of airflow velocity (in m/s), used for scaling and coloring.
  > airVol (Numeric): The total air change per hour (ACH), displayed in the description panel.
  > Returns:
  > Sketchup::Entities — The entities collection within a newly created group that contains all visual elements (arrows, text labels, and legend panel) added to the active model.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-room_visulization"></a>`self.room_visulization`
- **Type:** Class Method
- **Parameters:** vent
- **Comments:**
  > Function:
  > Visualizes air change rates (in ACH) for rooms in a SketchUp model using colored 3D text labels.
  > The method creates a group of entities, assigns colors based on ventilation values,
  > and places labeled 3D text at the center of each room to represent its air change coefficient.
  > Parameters:
  > vent : Hash
  > A dictionary mapping space IDs to their respective air change per hour (ACH) values.
  > Keys are identifiers for spaces, and values are numerical air change coefficients.
  > Returns:
  > None
  > This method does not return a value. It modifies the SketchUp model by adding visual elements
  > (colored 3D text labels) to represent ventilation data within the model space.

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-run_auto_contamx"></a>`self.run_auto_contamx`
- **Type:** Class Method
- **Parameters:** prjdict, t0, max_iteration
- **Comments:**
  > """
  > Function
  > Run the automatic CONTAM simulation process using a generated Python script.
  > This method generates a Python script that executes CONTAM simulations by calling
  > the `iterateProjects` function from the `MoosasPy` module. It prepares the script
  > with project and zone file lists from a specified directory and runs it via the
  > system's Python interpreter. The working directory is temporarily changed to the
  > Python scripts location during execution, and restored afterward.
  > Parameters
  > prjdict : str
  > Directory path containing the project (.prj) and zone (.heat) files for simulation.
  > t0 : float, optional
  > Outdoor temperature setting for the simulation (default is 20°C).
  > max_iteration : int, optional
  > Maximum number of iterations allowed in the simulation process (default is 10).
  > Returns
  > bool
  > Returns True if the simulation script executes successfully without exceptions.
  > Returns False if an exception occurs during system execution, after logging the error.
  > """

---

###### <a id="moosasvent-rb-class-moosasvent-method-self-calculate_rooomheat"></a>`self.calculate_rooomheat`
- **Type:** Class Method
- **Parameters:** model
- **Comments:**
  > Function:
  > Calculate the total heat load for each room in the building model, including solar radiation, occupant heat gain, equipment heat gain, and lighting heat gain.
  > Parameters:
  > model : OpenStudio::Model::Model
  > The OpenStudio model object containing the building spaces and thermal zones.
  > Used to access space-level settings and geometric properties for heat load calculation.
  > Returns:
  > roomheat : Array<Float>
  > An array of total heat loads in watts for each space in the model.
  > Each element represents the summed heat gain from solar radiation, occupants,
  > equipment, and lighting for the corresponding space.

---


---


---

## <a id="moosasweather-rb"></a>MoosasWeather.rb

### Classes

#### <a id="moosasweather-rb-class-moosasweather"></a>Class: `MoosasWeather`

| Method | Type | Parameters |
|--------|------|------------|
| `self.load_data` | Class Method | None |
| `self.reset_weather_data_to_ui` | Class Method | None |
| `self.update_weather_station` | Class Method | sid |
| `self.load_weather_stations_data` | Class Method | None |
| `self.update_weather_stations_data` | Class Method | city, write |
| `self.load_singleton` | Class Method | None |
| `self.get_weather_stations` | Class Method | None |
| `self.get_all_stations_id` | Class Method | None |
| `initialize` | Instance Method | None |
| `self.include_epw_file` | Class Method | None |
| `self.execute_MoosasWeather` | Class Method | epw_file, cityname, pwd |
| `get_climate_zone` | Instance Method | temperture |
| `get_city_station_weather_data` | Instance Method | sid |
| `get_weather_in_days` | Instance Method | None |
| `calculate_ave_out_tem_night` | Instance Method | day, workStart, workEnd |
| `init_summer_winter_day_number` | Instance Method | settings |
| `calculate_day_type` | Instance Method | d |
| `self.get_year_enthalpy` | Class Method | None |
| `get_station_id` | Instance Method | None |
| `to_array` | Instance Method | None |
| `to_json_string` | Instance Method | None |

##### Method Details

###### <a id="moosasweather-rb-class-moosasweather-method-self-load_data"></a>`self.load_data`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Loads and initializes weather data for a default station (Beijing) and creates a new instance of cumulative sky data.
  > This method invokes the weather station data loading process, sets the station ID to "545110" (corresponding to Beijing),
  > initializes the singleton instance of MoosasWeather, and instantiates a new MoosasCumSky object using the selected station ID.
  > It serves as an initialization routine for weather and sky condition data processing.
  > Parameters
  > None
  > This method does not accept any parameters.
  > Returns
  > MoosasCumSky
  > A new instance of MoosasCumSky initialized with the default station ID ("545110").
  > The returned object represents cumulative sky conditions data for the specified station.
  > Notes
  > - The station ID is hardcoded to "545110", which refers to Beijing.
  > - The method relies on the MoosasWeather class to load and store weather station data.
  > - The MoosasCumSky instance is stored in the global variable `$current_CumSky`.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-reset_weather_data_to_ui"></a>`self.reset_weather_data_to_ui`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > reset_weather_data_to_ui
  > Reset weather data and send it to the user interface for display. This method sends station data and current station ID to the frontend, reloads the singleton instance of weather data, and updates the weather chart with the latest JSON representation of the weather data.
  > Parameters
  > None
  > This is a class method with no parameters.
  > Returns
  > nil
  > This method does not return a value.
  > """
  > 将数据传到前端进行显示

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-update_weather_station"></a>`self.update_weather_station`
- **Type:** Class Method
- **Parameters:** sid
- **Comments:**
  > """
  > Function
  > Updates the weather station configuration and refreshes related components with new data.
  > Parameters
  > sid : String or Integer
  > The station ID to set as the current weather station. This identifier is used to configure
  > the MoosasWeather singleton instance and initialize a corresponding cumulative sky object.
  > Returns
  > nil
  > This method does not return a value. It performs side effects including updating global state
  > (MoosasWeather.station_id, $current_CumSky) and sending updated weather chart data via MoosasWebDialog.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-load_weather_stations_data"></a>`self.load_weather_stations_data`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Load weather station data from a CSV file and store it in a class variable.
  > This method reads a CSV file containing weather station information, parses each row,
  > and populates a class-level hash `@stations` with structured data indexed by station ID.
  > The file is expected to contain columns: station ID, city, province, latitude, longitude,
  > elevation, and air pressure. In case of an error during file reading or parsing,
  > the exception is logged and an error message is printed.
  > Parameters
  > None
  > This is a class method with no parameters.
  > Returns
  > nil
  > This method does not return any value. It modifies the class variable `@stations` in place.
  > If an error occurs, it logs the exception and prints an error message to stdout.
  > """
  > 加载气象数据数据站点参数

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-update_weather_stations_data"></a>`self.update_weather_stations_data`
- **Type:** Class Method
- **Parameters:** city, write
- **Comments:**
  > """
  > Function
  > Update weather station data for a given city and optionally write the updated data to a CSV file.
  > Parameters
  > city : Array
  > An array containing city data in the following order:
  > [station_id, city_name, province_name, latitude, longitude, elevation, air_pressure].
  > The first element (station_id) is used as the key in the internal `@stations` hash.
  > write : bool, optional
  > If True (default), writes the updated stations data to the destination CSV file.
  > If False, only updates the in-memory data without persisting to disk.
  > Returns
  > None
  > This method does not return any value. It modifies the class-level instance variable `@stations`
  > and optionally writes the updated data to a file.
  > """
  > 更新气象数据数据站点参数，先加载再更新

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-load_singleton"></a>`self.load_singleton`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > load_singleton
  > Initializes and loads weather data for the singleton instance of MoosasWeather.
  > If no station ID is set, assigns a default station ID. Then fetches the city and station weather data
  > using the station ID and stores the singleton instance in the global variable `$weather`.
  > Parameters
  > None
  > This method does not take any parameters.
  > Returns
  > MoosasWeather
  > Returns the singleton instance of MoosasWeather after loading the weather data.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-get_weather_stations"></a>`self.get_weather_stations`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Organizes weather stations by province.
  > Parameters
  > None
  > This is a class method with no parameters.
  > Returns
  > Hash
  > A hash where keys are province names (as strings) and values are arrays of station data hashes.
  > Each station data hash contains information about a weather station.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-get_all_stations_id"></a>`self.get_all_stations_id`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Retrieve all station IDs from the class-level stations collection.
  > Parameters
  > None
  > Returns
  > Array
  > A list of station IDs (strings or integers) extracted from the 'sid' field of each station in @stations.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-initialize"></a>`initialize`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Initializes a new instance of the class.
  > Parameters
  > None
  > This constructor does not accept any parameters.
  > Returns
  > None
  > This method does not return a value; it is used for object initialization only.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-include_epw_file"></a>`self.include_epw_file`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > include_epw_file
  > Prompts the user to select an EPW or CSV weather file via a file open dialog,
  > then requests the city name through an input dialog. Processes the selected
  > weather file using the specified city name by calling `execute_MoosasWeather`,
  > reloads the updated weather stations data, and returns the generated location.
  > Parameters
  > None
  > This is a class method that takes no parameters. It interacts with the user
  > through UI dialogs to obtain necessary inputs (file path and city name).
  > Returns
  > str or nil
  > Returns the generated location string if a file was successfully selected and processed.
  > Returns nil if no file was selected (i.e., the user canceled the file selection dialog).
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-execute_moosasweather"></a>`self.execute_MoosasWeather`
- **Type:** Class Method
- **Parameters:** epw_file, cityname, pwd
- **Comments:**
  > Function:
  > Executes a Python script via Ruby to process weather data from an EPW file using the MoosasPy library.
  > This method changes the working directory to the specified Python path, runs the external Python
  > script to import and handle the EPW file, writes the resulting session ID (sid) to a temporary file,
  > reads it back, and returns the session identifier.
  > Parameters:
  > epw_file : str
  > The file path to the EnergyPlus Weather (EPW) file to be processed.
  > cityname : str
  > The name of the city associated with the weather data, used during processing.
  > pwd : str, optional
  > The directory path where the Python executable and related scripts are located.
  > Defaults to `MPath::PYTHON`.
  > Returns:
  > str or None
  > Returns the session ID (sid) as a string if the execution is successful and the sid is written
  > to the temporary file. Returns `None` if an error occurs during execution.

---

###### <a id="moosasweather-rb-class-moosasweather-method-get_climate_zone"></a>`get_climate_zone`
- **Type:** Instance Method
- **Parameters:** temperture
- **Comments:**
  > Function:
  > Determines the climate zone for building thermal design based on temperature data, following the Chinese standard GB 50176.
  > The classification primarily uses the average temperatures of the coldest month (January) and hottest month (July),
  > with secondary indicators being the number of days with daily average temperature ≤5°C or ≥25°C.
  > Parameters:
  > temperture : Array<Numeric>
  > An array of hourly temperature values over a year, expected to be 8760 elements long (365 days × 24 hours).
  > This method converts it into daily average temperatures for further analysis.
  > Returns:
  > String
  > A string representing the climate zone classification as defined by GB 50176, one of:
  > "climate_zone1", "climate_zone2", "climate_zone3", "climate_zone4", or "climate_zone5",
  > based on primary (monthly averages) and secondary (cumulative degree-day) criteria.

---

###### <a id="moosasweather-rb-class-moosasweather-method-get_city_station_weather_data"></a>`get_city_station_weather_data`
- **Type:** Instance Method
- **Parameters:** sid
- **Comments:**
  > """
  > Function
  > Retrieve weather data for a specified station ID and compute associated climate zone.
  > Parameters
  > sid : String or Integer
  > The station ID used to locate the corresponding weather data file.
  > This ID is used to access station metadata and load the associated CSV file.
  > Returns
  > Array<Hash>
  > An array of hashes containing parsed weather data records. Each hash includes:
  > - "t" : Float, temperature (°C)
  > - "d" : Float, moisture content (g/kg)
  > - "gt" : Float, ground surface temperature (°C)
  > - "p" : Float, atmospheric pressure (hPa)
  > - "rt" : Float, global solar radiation (W/m²)
  > - "ws" : Float, wind speed (m/s)
  > - "wd" : Float, wind direction (degrees from north)
  > If file reading fails, returns an empty array and logs the error.
  > """
  > if @station_id == sid
  > return @weather_data
  > end

---

###### <a id="moosasweather-rb-class-moosasweather-method-get_weather_in_days"></a>`get_weather_in_days`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_weather_in_days
  > Splits the hourly weather data into daily segments, each containing 24 hours of data.
  > Parameters
  > None
  > This method does not take any parameters. It operates on the instance variable `@weather_data`.
  > Returns
  > days : list of lists
  > A list where each element is a sublist representing one day's worth of weather data.
  > Each sublist contains 24 consecutive elements from `@weather_data`, corresponding to 24 hours.
  > The total number of days is determined by integer division of the length of `@weather_data` by 24.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-calculate_ave_out_tem_night"></a>`calculate_ave_out_tem_night`
- **Type:** Instance Method
- **Parameters:** day, workStart, workEnd
- **Comments:**
  > """
  > Function
  > calculate_ave_out_tem_night
  > Calculates the average outdoor temperature during nighttime hours, excluding the working period.
  > Parameters
  > day : Array<Hash>
  > An array of 24 hashes representing hourly data for a single day. Each hash must contain a key "t" representing the temperature at that hour.
  > workStart : Integer
  > The starting hour of the work period (1-based index), used to determine the beginning of the excluded interval.
  > workEnd : Integer
  > The ending hour of the work period (1-based index), used to determine the end of the excluded interval.
  > Returns
  > Float
  > The average temperature during the non-working (nighttime) hours. This is computed as the mean of the "t" values from the hours before `workStart` and after `workEnd-1`, inclusive.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-init_summer_winter_day_number"></a>`init_summer_winter_day_number`
- **Type:** Instance Method
- **Parameters:** settings
- **Comments:**
  > Function:
  > Initializes the day-of-year numbers for the start and end dates of summer and winter seasons based on provided settings.
  > Stores the computed day numbers as instance variables (@sStartN, @sEndN, @wStartN, @wEndN) for later use in seasonal calculations.
  > Parameters:
  > settings : Hash
  > A hash containing configuration values with the following required keys:
  > - "year" : Integer, the year for which the day numbers are calculated.
  > - "sStartM": Integer, the month of the summer start date.
  > - "sStartD": Integer, the day of the summer start date.
  > - "sEndM"  : Integer, the month of the summer end date.
  > - "sEndD"  : Integer, the day of the summer end date.
  > - "wStartM": Integer, the month of the winter start date.
  > - "wStartD": Integer, the day of the winter start date.
  > - "wEndM"  : Integer, the month of the winter end date.
  > - "wEndD"  : Integer, the day of the winter end date.
  > Returns:
  > None
  > This method does not return a value. It sets the following instance variables:
  > - @sStartN : Integer, day of the year for summer start date.
  > - @sEndN   : Integer, day of the year for summer end date.
  > - @wStartN : Integer, day of the year for winter start date.
  > - @wEndN   : Integer, day of the year for winter end date.

---

###### <a id="moosasweather-rb-class-moosasweather-method-calculate_day_type"></a>`calculate_day_type`
- **Type:** Instance Method
- **Parameters:** d
- **Comments:**
  > """
  > Function
  > calculate_day_type
  > Determines the type of day based on a given day number relative to predefined
  > start and end days of summer and winter periods.
  > Parameters
  > d : Integer
  > The day number (e.g., day of the year) to be classified. Assumed to be a valid
  > numeric value representing a calendar day.
  > Returns
  > Integer
  > Returns an integer indicating the day type:
  > - 1 if the day falls within the summer period (inclusive of boundaries),
  > - 2 if the day falls within the winter period (inclusive of boundaries, with possible wrap-around logic),
  > - 0 if the day falls in neither summer nor winter, i.e., considered a shoulder or neutral period.
  > """
  > 夏季

---

###### <a id="moosasweather-rb-class-moosasweather-method-self-get_year_enthalpy"></a>`self.get_year_enthalpy`
- **Type:** Class Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Computes the enthalpy values for each weather data entry across a year.
  > This method iterates over the class-level weather data array (`@weather_data`),
  > calculates the enthalpy for each record using temperature (`t`) and absolute humidity (`d`)
  > via the `MoosasThermalLoad.calculate_enthalpy_using_absolute_humandity` method,
  > and collects the results in an array.
  > Parameters
  > None
  > This is a class method that uses the class variable `@weather_data` which is expected
  > to be an array of hashes, each containing at least the keys:
  > - "t" : float or int
  > Temperature value (unit typically in °C unless otherwise specified).
  > - "d" : float or int
  > Absolute humidity value (typically in kg moisture/kg dry air).
  > Returns
  > list of float
  > An array containing the calculated enthalpy values for each weather data point,
  > in the same order as `@weather_data`. Each value represents the specific enthalpy
  > computed from the corresponding temperature and humidity.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-get_station_id"></a>`get_station_id`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > get_station_id
  > Returns the value of the instance variable @station_id.
  > Parameters
  > None
  > Returns
  > @station_id : any type
  > The current value of the instance variable @station_id. The return type depends on what has been assigned to @station_id.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-to_array"></a>`to_array`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > """
  > Function
  > Converts weather data into an array of temperature values.
  > Parameters
  > None
  > Returns
  > List[List[float or Any]]
  > A list of lists, where each inner list contains the temperature value (from key "t")
  > of a weather data entry. Currently, only the temperature field is extracted and included.
  > """

---

###### <a id="moosasweather-rb-class-moosasweather-method-to_json_string"></a>`to_json_string`
- **Type:** Instance Method
- **Parameters:** None
- **Comments:**
  > Function:
  > Converts the weather data stored in the instance variable @weather_data into a JSON-formatted string representation.
  > Each weather data entry is transformed into a JSON object with abbreviated field names and then combined into a JSON array.
  > Parameters:
  > None
  > Returns:
  > str: A JSON-formatted string representing an array of weather data objects.
  > Each object contains the following fields:
  > - t: temperature
  > - d: date or time
  > - gt: ground temperature (or similar measurement)
  > - p: pressure
  > - rt: real-time value (or reading time)
  > - ws: wind speed
  > - wd: wind direction

---


---


---

## <a id="moosaswebdialog-rb"></a>MoosasWebDialog.rb

### Classes

#### <a id="moosaswebdialog-rb-class-moosaswebdialog"></a>Class: `MoosasWebDialog`

| Method | Type | Parameters |
|--------|------|------------|
| `self.show_ui` | Class Method | tab |
| `self.get_long_value` | Class Method | element_id |
| `self.receive` | Class Method | message |
| `self.send` | Class Method | command, params |
| `self.send_weather_data` | Class Method | data |
| `self.set_long_value` | Class Method | long_message |

##### Method Details

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-show_ui"></a>`self.show_ui`
- **Type:** Class Method
- **Parameters:** tab
- **Comments:**
  > """
  > Function
  > Displays the user interface dialog and initializes related components, including action callbacks and weather data reset.
  > Optionally navigates to a specified tab if provided.
  > Parameters
  > tab : str or nil, optional
  > The name of the tab to display after showing the UI. If nil, no tab is selected automatically. Default is nil.
  > Returns
  > None
  > This method does not return a value. It performs side effects such as displaying the UI dialog, setting up callbacks,
  > and optionally switching to a specified tab.
  > """

---

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-get_long_value"></a>`self.get_long_value`
- **Type:** Class Method
- **Parameters:** element_id
- **Comments:**
  > """
  > Function
  > Retrieves the long value of a specified element from the dialog.
  > Parameters
  > element_id : int or string
  > The identifier of the element whose value is to be retrieved.
  > Returns
  > int or nil
  > The long integer value of the specified element, or nil if the element
  > does not exist or no value is set.
  > """

---

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-receive"></a>`self.receive`
- **Type:** Class Method
- **Parameters:** message
- **Comments:**
  > """
  > Function
  > Processes an incoming message from a web interface and executes corresponding commands
  > based on the command type. This method acts as a router for various application-level
  > operations such as analysis, rendering, model manipulation, and settings update.
  > Parameters
  > message : str
  > A string message received from the web dialog, formatted as a command followed by
  > optional parameters, separated by the payload delimiter (`|`). The first part is
  > the command name; subsequent parts contain parameter data, often in JSON or
  > key-value format.
  > Returns
  > None
  > This method does not return a value. It performs side effects such as triggering
  > analyses, updating UI states, modifying model data, or sending responses back to
  > the web interface. If the Moosas utility is not active, the method returns early
  > with no action.
  > """

---

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-send"></a>`self.send`
- **Type:** Class Method
- **Parameters:** command, params
- **Comments:**
  > """
  > Function
  > Sends a command with parameters to a dialog interface by generating a JSON string and executing it as a script.
  > Parameters
  > command : String
  > The command name to be sent, typically representing an action to be performed in the receiving environment.
  > params : Hash
  > A hash of parameters associated with the command, containing key-value pairs that provide additional data or options.
  > Returns
  > nil
  > This method does not return a value. In case of an exception, it logs the error and continues execution.
  > """

---

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-send_weather_data"></a>`self.send_weather_data`
- **Type:** Class Method
- **Parameters:** data
- **Comments:**
  > """
  > Function
  > Sends weather data to a web dialog by executing a JavaScript function within the dialog's context.
  > Parameters
  > data : String
  > A string containing weather-related data that will be passed to the JavaScript function
  > `Skp.receive_weather_data` in the web dialog.
  > Returns
  > None
  > This method does not return a value. It executes a script asynchronously and handles errors internally.
  > Notes
  > The method attempts to execute a JavaScript call `Skp.receive_weather_data(data)` within the context
  > of a web dialog referenced by the class variable `@dialog`. If an exception occurs during execution,
  > it prints an error message and logs the exception using `MoosasUtils.rescue_log`.
  > """

---

###### <a id="moosaswebdialog-rb-class-moosaswebdialog-method-self-set_long_value"></a>`self.set_long_value`
- **Type:** Class Method
- **Parameters:** long_message
- **Comments:**
  > Function:
  > Set the inner HTML of an element with ID 'long_msg' using JavaScript execution within a dialog.
  > Parameters:
  > long_message : str
  > The string content to be set as the innerHTML of the element with ID 'long_msg'.
  > Returns:
  > None
  > This method does not return any value.

---


---


---

## <a id="mpath-rb"></a>MPath.rb


---

