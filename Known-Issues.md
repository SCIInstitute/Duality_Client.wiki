## Intersecting Transparent Objects

Currently, intersecting transparent objects are not rendered properly. The rendering of a transparent object intersecting with an opaque object or a transparent object intersecting with a volumetric object is not affected by this issue.

Rendering of transparent objects is currently performed as follows: For each `GeometryDataset`, the indices of vertices with non-zero alpha-value are initially stored in the `m_indicesTransparent` vector. Whenever the scene is rotated, the ordering of the indices is updated such that the corresponding vertices are rendered back-to-front with respect to the user's point of view. Finally, the ordering of the `SceneNode`s themselves is updated such that the objects are rendered back-to-front with respect to the user's point of view. 

**How to fix it:** Instead of maintaining separate vectors for each `GeometryDataset`, the transparent vertices of each `GeometryDataset` must be extracted during the initialization phase and merged into a new `GeometryDataset`. Sorting the indices of this dataset will then result in a global sorting (instead of multiple local sortings) of the transparent vertices.