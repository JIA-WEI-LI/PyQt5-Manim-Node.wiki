# Program Logic - Node、Edge、Socket

> 下圖為 Node、Edge、Socket 相關類別內部參數、內定義類總覽
```mermaid
classDiagram
    Serializable <|-- Node
    Serializable <|-- Edge
    Serializable <|-- Socket
    Serializable : int id
    Serializable: serialize()
    Serializable: deserialize(data)
    Node <-- NodeGraphicsNode
    Node <-- NodeContentWidget
    Serializable <|-- NodeContentWidget
    Edge <-- NodeGraphicsEdge
    NodeGraphicsEdge <|-- NodeGraphicsEdgeDirect
    NodeGraphicsEdge <|-- NodeGraphicsEdgeBezier
    NodeGraphicsEdge .. EdgeColor
    Socket <-- NodeGraphicsSocket
    NodeGraphicsSocket .. SocketColor
    namespace NODE{
        class Node{
            Scene scene
            string title = "Undefined Node"
            List~int~ input = [ ]
            List~int~ output = [ ]
            int sockSpace = 30
            \n
            NodeContentWidget content
            NodeGraphicsNode graphicsNode
            setPos( x, y)
            @title(value)
            getSocketPosition(index, position, space:int=0) List~float,float~
            updateConnectedEdges( )
            remove( )
            serialize( )
            deserialize( )
            }
        class NodeGraphicsNode{
            <<Graphics>>
            Node node
            \n
            NodeContentWidget content
            mouseMoveEvent( event: QGraphicsSceneMouseEvent )
            mouseReleaseEvent( event: QGraphicsSceneMouseEvent )
            @title(value)
            boundingRect() QRect(0,0,int,int)
            initUI( )
            initTitle( )
            initContent( )
            initSockets( ) pass
            paint( painter:QPainter, QStyleOptionGraphicsItem, widget=None )
        }
        class NodeContentWidget{
            Node node
            int socketSpace = 23
            List contentLists = [ ]
            QVBoxLayout vboxLayout
            addCheckbox(text)
            addComboBox(items:list=["List 1", "List 2", "List 3"])
            addLabel(text:str, isOutput=False)
            addLineEdit(text:str)
            addProgressBar(label:str="Value", minimum:int=0, maximum:int=10)
            addPushButton(text:str)
            addSpinBox(label:str="Value")
            setEditingFlag(value)
            serialize( )
            deserialize(data, hashmap)
        }
    }
    namespace EDGE{
        class Edge{
            Scene scene
            -string start_socket = None
            -string end_socket = None
            Socket start_socket = None 
            Socket end_socket = None 
            int edge_type = EDGE_TYPE_DIRECT
            @start_socket(value)
            @end_socket(value)
            @edge_type(value)
            updatePositions( )
            remove_from_sockets( )
            remove( )
            serialize( )
            deserialize( )
        }
        class NodeGraphicsEdge{
            <<Graphics>>
            Edge edge
            List posSource = ~int,int~
            List posDestination = ~int,int~
            setSource(x, y)
            setDestination(x, y)
            boundingRect( ) QRectF
            shape( )
            paint( painter:QPainter, QStyleOptionGraphicsItem, widget=None)
            intersectsWith(p1, p2) bool
            calcPath( )
        }
        class NodeGraphicsEdgeDirect{
            <<Graphics>>
            calcPath( ) QPainterPath
        }
        class NodeGraphicsEdgeBezier{
            <<Graphics>>
            calcPath( ) QPainterPath
        }
        class EdgeColor{
            <<color_manager>>
            PEN_COLOR
            PEN_SELECTED_COLOR
            PEN_DRAGGING_COLOR
        }
    }
    namespace SOCKET{
        class Socket{
        Node node
        int index = 0
        int position = LEFT_BOTTOM
        int socket_type = 1
        int space = 0
        bool muliti_edges = True
        getSocketPosition(space)
        addEdge(edge)
        removeEdge(edge)
        removeAllEdges( )
        serialize( )
        deserialize( )
        }
        class NodeGraphicsSocket{
            <<Graphics>>
            Socket socket
            -float radius = 7.0
            -float outline_width = 1.0
            paint( painter:QPainter, QStyleOptionGraphicsItem, widget=None)
            boundingRect( )
        }
        class SocketColor{
            <<color_manager>>
            PEN_COLOR
            BRUSH_COLORLIST
        }
    }

```