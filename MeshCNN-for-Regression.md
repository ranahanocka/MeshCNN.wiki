This code base supports the experiments from the MeshCNN paper, which performed discriminative tasks, such as classification and segmentation. But it is possible to modify MeshCNN to do regression tasks. Here are some tips and pointers:

# Example of MeshCNN with Regression
We used MeshCNN for surface reconstruction in [Point2Mesh](https://ranahanocka.github.io/point2mesh/). Check out our [implementation](https://github.com/ranahanocka/Point2Mesh/).

# Loss Functions
There are many different options here, but the two most common are the [bi-directional chamfer distance](https://github.com/ranahanocka/point2mesh/blob/24d34b4d6926e8a98fc33b18640a3f9e3b647a18/models/losses.py#L63) (requires sampling meshes and comparing the pointsets). Or simply the MSE between corresponding vertices (but this requires vertex correspondence for ground-truth).

# Input Features
You should add a function in [mesh_prepare.py](https://github.com/ranahanocka/MeshCNN/blob/master/models/layers/mesh_prepare.py). For example:
```
    def mid_point(mesh, features):
        for edge_id, edge in enumerate(mesh.edges):
            features[edge_id].extend(list((mesh.vs[edge[0]] + mesh.vs[edge[1]]) / 2))
```

Then also, you should add `mid_point` to the list of feature extractors in this [line](https://github.com/ranahanocka/MeshCNN/blob/5af7b9c39d3e871b052f9c4c4315fb03f5f92992/models/layers/mesh_prepare.py#L316
):

so it would read:

`for extractor in [dihedral_angle, symmetric_opposite_angles, symmetric_ratios, mid_point]`
