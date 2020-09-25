Welcome to the MeshCNN wiki!

# News
* _Oct 21 2019_ - added Dropbox link to messy scripts which calculates how to transfer segmentation files from the high res version to the low res version

# Links
* [Data Processing](https://github.com/ranahanocka/MeshCNN/wiki/Data-Processing)

* [Segmentation](https://github.com/ranahanocka/MeshCNN/wiki/Segmentation)

* [Code Options](https://github.com/ranahanocka/MeshCNN/wiki/Code-Options) (read if running on different datasets from this repo!)

* [MeshCNN for Regression](https://github.com/ranahanocka/MeshCNN/wiki/MeshCNN-for-Regression)

# Misc
* If you want to use MeshCNN for regression tasks, please note that there is an unnecessary ReLU at the end of the segmentation network. While this doesn't seem to make much of a difference for the segmentation task, it will hurt performance in regression (only predict positive values) if it is not removed.