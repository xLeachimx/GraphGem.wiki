Welcome to the RGraph wiki!

This is a complete description of all methods available to the user

Class RGraph
***
def addNode name, content
   Creates a new node with given name and content

def addEdge from, to, directed, weight=nil
   Takes in the names of two nodes, whether the connection is directed and the weight of the edge
   Creates a new connection between the node with the name specified in from and the node with the name specified in to.
   If directed evaluated to true then the connection in the opposite direction is not created

def isNode? name
   Returns true iff there is a node named name

def getNode name
   Returns a GraphNode object of the name name

def getConnectionWeight from, to
   Returns the weight of the connection between the node named in from and the node named in to
   Returns nil if no such connection exists

def isConnected? from, to
   Returns true if a connection between the node named in from and the node named in to exists

def markNode name
   The node with the name specified in name now has it's marked field set to true

def unmarkNode name
   The node with the name specified in name now has it's marked field set to true

def refreshNodes
   Unmarks all nodes

def convertToCSVString
   Takes in a CSV string and integrates it into itself
   The CSV is of from From,FromContent,To,ToContent,Weight

def convertFromCSVString input
   Converts the current graph to the CSV form specified above