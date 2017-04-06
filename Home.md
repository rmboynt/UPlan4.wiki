UPlan Land Use Allocation Model 4.0
Developed at the Information Center for the Environment - University of California, Davis

UPlan is a simple urban growth model. This tool is used to visualize and report likely future urban growth patterns. The user defines a series of map and population parameters and the model spatially allocates expected new population into new urban commercial and residential classes. These classes are distributed into the model area according to rules that the user defines. The program is run using Esri’s ArcCatalog. To visualize the model outputs in ArcMap, the user opens the land parcel feature (layer) used in the modeling. The table join command is then used to attach output tables portraying the number of acres allocated by land use type in each parcel.  

The goals for this model are to: (1) allow for the rapid development and implementation of a GIS based model projecting urban growth for relatively small regions such as counties, and (2) that inputs should be able to be locally derived, and be available to practitioners in most regions with modest data preparation. 

These goals preclude some forms of complex tools and limit the model’s ability to handle complex economic interactions. If addressing complex, interregional interactions are a priority, UPlan is not the appropriate tool, and we encourage you to look at PECAS, UrbanSim 2, MUSSA II, or other models more appropriate to handle those factors. 

UPlan 4.0 is the fourth major update to the original UPlan model and is fully reprogrammed in Python and is programmed to run using ArcGIS 10.3 within ArcToolbox. 