## Browse view

OPC UA Address Space Model Designer provides many views of the model. One of them is a browse view. In this view the model is shown from the viewpoint of the server. The browse view helps to understand the Information Model idea. The main purpose of using the browse view is to show how the OPC UA server "sees" the connections between model nodes, references and organization of the model structure. Using the browse view, the user can easily modify the classic model and check if the result comes up to expectations. Below there is a diagram that shows the same model elements in the classic model view, browse view and in OPC UA server.

![Figure 1:Model view, browse view and OPC UA client](https://github.com/mpostol/ASMD/wiki/_Media/BrowseViewTree.jpg)

As far as model verification is concerned it is important that Browse View offers an alternative (to OPC Foundation’s Model Compiler) model compilation procedure. If any error occurs during compilation special error nodes are created (see figure be-low):

![Figure 2:Error in the model](https://github.com/mpostol/ASMD/wiki/_Media/ErrorInTheModel.jpg)
