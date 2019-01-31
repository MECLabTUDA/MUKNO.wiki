# Overview
This codebase was published along with our IPCAI 2019 submission "Towards an automatic preoperative pipeline for image-guided temporal bone surgery".
It includes necessary libraries for image processing and trajectory planning at the temporal bone.

# License
Published under the GNU LGPL license version 3.

# Dependencies
boost (https://www.boost.org/)
Eigen (http://eigen.tuxfamily.org/index.php?title=Main_Page)
loki (http://loki-lib.sourceforge.net/)
GrisFramework (one of our own repositories here)
ACVD (https://github.com/valette/ACVD)
The Computational Geometry Algorithms Library (CGAL) (https://www.cgal.org/)
Open Motion Planning Library (OMPL) (http://ompl.kavrakilab.org/)
Qt (https://www.qt.io/)
The Visualization Toolkit (VTK) (https://vtk.org/)
Insight Segmentaiton and Registration Toolkit (ITK) (https://itk.org/)

# Known good configurations
Tested only with Microsoft Visual Studio 2015, x64, release.
boost 1.59
Eigen 3.2.7
loki -
GrisFramework 0.6
ACVD -
CGAL 4.7
OMPL 1.2.1
Qt 5.7
VTK 7.1.1
ITK 4.11

# Libraries 
_MukCommon_ includes interfaces, basic geometric tools and classes shared by the other libraries
_MukAlgorithm_ and _MukImaging_ are used to create an image pipeline as a direct acyclic graph and wraps, among others, ITK and VTK algorithms.
_MukPathPlanning_ defines motion planning algorithms, e.g. a Spline-Based RRT-connect.
_MukEvaluation_ features a small set of statistic components.
_MukVisualization_ provides classes that visualize trajectories, search graphs, surfaces meshes and other stuff via VTK.
_MukAppModels_ wraps the above to provide short and easy handling of the concepts of running image processing pipelines, perform trajectory planning, visualize and evaluate results.

# Applications
Activate the application Utilities_IPCAI2019 in cmake to include the executable for running experiments based on our publication.
Unfortunately, we cannot make the medical data publically available at the moment, so you have to find other data to perform own experiments. 
We suggest you try the publically available data set published with this paper:
"Gerber, Nicolas, et al. "A multiscale imaging and modelling dataset of the human inner ear." Scientific data 4 (2017): 170132."
