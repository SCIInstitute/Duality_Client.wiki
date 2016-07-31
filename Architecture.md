## Server Communication and Scene Parsing

[[https://github.com/SCIInstitute/Duality_Client/blob/master/doc/Duality0.png]]

The `SceneLoader` connects to the server. The server provides the `SceneLoader` with `SceneMetadata` for each scene the server knows. When the user selects a scene, the `SceneLoader` downloads the corrsponding scene definition JSON from the server. The JSON is parsed using a `SceneParser`; the output is a `Scene`. The `SceneLoader` owns the currently loaded `Scene` and creates a `SceneController2D` and a `SceneController3D`. `SceneController2D` and a `SceneController3D` are the interfaces through which the 2d-view and the 3d-view interact with the loaded scene.

## Scene Composition and Data Retrieval

[[https://github.com/SCIInstitute/Duality_Client/blob/master/doc/Duality1.png]]

A scene is composed of multiple `SceneNode`s. Each `SceneNode` corresponds to a scene object in the scene definition JSON. A scene node is either a `GeometryNode` or a `VolumeNode`. A `SceneNode` contains the actual geometric or volumetric data (`GeometryDataset` or `VolumeDataset`) as well as other information specific to the particular type of node, e.g., a `TransferFunction` in case of a `VolumeNode`, or transformation matrices which are applied to the vertices in case of a `GeometryDataset`.

In Duality, the concept of an object which must be loaded from data, e.g., a `GeometryDataset`, a `VolumeDataset`, or a `TransferFunction`, is decoupled from the way in which this data is provided. `DataProvider` is an interface which can be implemented by a class this is able to provide appropriate data from which the object can be constructed. `DownloadProvider` provides data by calling a method on the server which downloads a file from the scene definition directory on the server. `PythonProvider` provides data by calling a method on the server which executes a Python script with a set of parameters which are passed to the method. The type of `DataProvider` to be used is defined in the scene definition JSON for each object. `DownloadProvider` and `PythonProvider` are associated with a `DataCache` which allows to bypass the server-call by caching data in the client's file system.   

## Rendering

[[https://github.com/SCIInstitute/Duality_Client/blob/master/doc/Duality2.png]]

The diagram shows the situation for 2d-rendering. The situation for 3d-rendering is completely analogous. The names of the corresponding classes have the suffix "3D" instead of "2D".

Rendering is performed by traversing the list of `SceneNode`s which constitute the scene and dispatching the rendering of each node to a renderer of the apprpopriate type. `RenderDispatcher2D` dispatches the rendering to either a `GeometryRenderer2D` or a `VolumeRenderer2D`. `RenderParameters2D` contains information that determines how the scene is rendered, e.g., the currently selected slice, rotation, translation, zoom, etc. `MVP2D` is responsible for calculating the model-view-projection matrix.