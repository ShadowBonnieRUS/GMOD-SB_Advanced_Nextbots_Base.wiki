Here are descriptions for functions used in NodeGraph module.

[Marks help](https://github.com/ShadowBonnieRUS/GMOD-SB_Advanced_Nextbots_Base/wiki/Functions-(Marks))
***
### 🔹 SBAdvancedNextbotNodeGraph.Load
Attempts to load NodeGraph data from `.ain` map file. Clears current NodeGraph.

Arguments: 0  
Returns: 1
1. bool | Returns true of success, false otherwise.
***
### 🔹 SBAdvancedNextbotNodeGraph.GetAllNodes
Returns all nodes from current NodeGraph.

Arguments: 0  
Returns: 1
1. table | Table of nodes.
***
### 🔹 SBAdvancedNextbotNodeGraph.GetNodesCount
Returns nodes count in current NodeGrapg. Faster than `#SBAdvancedNextbotNodeGraph.GetAllNodes()`.

Arguments: 0  
Returns: 1
1. number | Nodes count.
***
### 🔹 SBAdvancedNextbotNodeGraph.GetNearestNode
Returns nearest node to given position. If ConVar `sb_anb_nodegraph_accurategetnearestnode` is 1, function will return nearest node to nearest connection to give position.

Arguments: 1
1. Vector | Position.

Returns: 1
1. any | Nearest node or nil.
***
### 🔹 SBAdvancedNextbotNodeGraph.GetNodeByID
Returns node with given ID.

Arguments: 1
1. number | Node ID.

Returns: 1
1. any | Nearest node or nil.
***
### 🔹 SBNodeGraphNode:GetOrigin
Returns origin of node.

Arguments: 0  
Returns: 1
1. Vector | Node origin.
***
### 🔹 SBNodeGraphNode:GetYaw
Returns yaw of node.

Arguments: 0  
Returns: 1
1. number | Node yaw.
***
### 🔹 SBNodeGraphNode:GetID
Returns ID of node.

Arguments: 0  
Returns: 1
1. number | Node ID.
***
### 🔹 SBNodeGraphNode:GetType
Returns type of node. See SBAdvancedNextbotNodeGraph.NODE_ Enums.

Arguments: 0  
Returns: 1
1. number | Node type.
***
### 🔹 SBNodeGraphNode:GetInfo
Returns info about node. 

Arguments: 0  
Returns: 1
1. number | Node info.
***
### 🔹 SBNodeGraphNode:GetZone
Returns zone of node. See SBAdvancedNextbotNodeGraph.AI_NODE_ZONE_ Enums.

Arguments: 0  
Returns: 1
1. number | Node zone.