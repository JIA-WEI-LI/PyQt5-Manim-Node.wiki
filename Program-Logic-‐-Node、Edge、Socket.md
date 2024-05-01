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
    NodeContentWidget <-- CheckBox
    NodeContentWidget <-- ComboBox
    NodeContentWidget <-- LineEdit
    NodeContentWidget <-- ControlledProgressBar
    NodeContentWidget <-- PushButton
    NodeContentWidget <-- SpinBox
    CheckBox <-- BCheckBox
    ControlledProgressBar <-- ControlledProgressBarStyle
    SpinBox <-- SpinBoxStyle
    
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
    namespace BLENDERSTYLEWIDGET{
        class CheckBox{
            <<Widget>>
            string text = text
            \n
            QHBoxLayout checkBoxLayout
            BCheckBox checkBox
            QLabel label
        }
        class BCheckBox{
            <<Widget>>
            bool isEnter = False
            QFont labelFont = "Times New Roman"
            QFontMetrics labelFontMetrics = labelFont
            paintEvent(event: QPaintEvent)
            enterEvent(event)
            leaveEvent(event)
        }
        class ComboBox{
            <<Widget>>
            -CustomItemDelegate delegate
            QLabel text_label
            mouse_enter(event)
            mouse_leave(event)
            paintEvent(event)
            showPopup(event)
        }
        class ControlledProgressBar{
            <<Widget>>
            string label = "Value"
            int minimum = 0
            int maximum = 100
            bool isEnter = False
            setRange(minimum: int, maximum: int)
            paintEvent( )
            mousePressEvent(event: QMouseEvent)
            mouseMoveEvent(event: QMouseEvent)
            mouseReleaseEvent(event: QMouseEvent)
            enterEvent(event: QEvent)
            leaveEvent(event: QEvent)
            updateProgress(event)
        }
        class ControlledProgressBarStyle{
            <<QStyle>>
            drawControl(element: QStyle.ControlElement, option: QStyleOption, painter: QPainter, widget: QWidget = None)
            drawProgressBar(option: QStyleOptionProgressBar, painter: QPainter)
        }
        class LineEdit{
            <<Widget>>
            string text
            float max_width
            \n
            QHBoxLayout hLayoutBox
            QLabel label
            QLineEdit lineEdit
            focusInEvent(event: QFocusEvent)
            focusOutEvent(event: QFocusEvent)
            resizeEvent(event)
            updateLabelWidth( )
        }
        class PushButton{
            <<Widget>>
            string text = ""
        }
        class SpinBox{
            <<Widget>>
            string label = "Value"
            int minimum = 0
            int maximum = 100000
            setRange(minimum: int, maximum: int)
            paintEvent(event)
            mousePressEvent(event: QMouseEvent)
            mouseMoveEvent(event: QMouseEvent)
            mouseReleaseEvent(event: QMouseEvent)
            updateSpin(spin)
        }
        class SpinBoxStyle{
            <<QStyle>>
            drawControl(element: QStyle.ControlElement, option: QStyleOption, painter: QPainter, widget: QWidget)
            drawSpinBox(option: QStyleOptionSpinBox, painter: QPainter)
            drawSpinBoxButtons(option: QStyleOption, painter: QPainter)
            drawSpinBoxButton(button: QStyleOptionSpinBox, option: QStyleOption, painter: QPainter)
        }
    }
```

## 基本架構 -- Node
### Node（節點邏輯框架） 
`Node(self, scene, title="Undefined Node", input=[], output=[])`
* Node 類別負責定義節點的基本屬性和行為，如節點的標題、輸入和輸出端口等。
* 繼承自 `Serializable`，可自行進行序列化。
* 內部代碼涵蓋
  * `getSocketPosition(index, position, space:int=0)`：可設置連結點位置
  * `updateConnectedEdges`：間接更新連結線段
  * `remove`：移除自身相關元件後，間接移除自身元件
* 透過繼承類別方法，可快速建立自製節點。
---
### NodeGraphicsNode（節點繪製）
`NodeGraphicsNode(self, node ,parent=None)`
* NodeGraphicsNode 負責在 GUI 界面上繪製節點的外觀，並處理與節點相關的圖形與事件交互。
* 它與 Node 類別相關聯，用於在 GUI 中顯示和操作對應的節點。
---
### NodeContentWidget（節點內容元件）
`NodeContentWidget(self, node, parent=None)`
* `NodeContentWidget` 可支援 `Node` 內部自行增列不同類型元件，透過調用 `BLENDERSTYLEWIDGET` 資料夾可獲得多個已定義元件內容
* 各元件使用 `@StyleSheet.apply(StyleSheet.NODE_CONTENT)` 裝飾詞繪製外觀（`CheckBox` 為另外使用 PyQt5 內建繪製）
* 內部代碼涵蓋，多數 `**kwargs` 支援 `height`、`tooltip`、`debug`：
  * `addCheckbox(self, text:str, **kwargs)`：新增二態複選框
  * `addComboBox(self, items:list=["List 1", "List 2", "List 3"], **kwargs)`：新增下拉式選單
  * `addLabel(self, text:str, isOutput=False, **kwargs)`：新增文字標籤，並可根據輸入或輸出改變置左或置右
  * `addLineEdit(self, text:str, **kwargs)`：新增單行文字輸入框
  * `addProgressBar(self, label:str="Value", minimum:int=0, maximum:int=10, **kwargs)`：新增可控制進度條，額外參數 `initial_percent`
  * `addPushButton(self, text:str, **kwargs)`：新增按紐
  * `addSpinBox(self, label:str="Value", **kwargs)`：新增可控制數值調整器，目前尚存問題
---

## 基本架構 -- Edge
### Edge（連結線邏輯框架）
`Edge(self, scene, start_socket:Socket=None, end_socket:Socket=None, edge_type=EDGE_TYPE_DIRECT)`
* 連結線用於表示節點之間的連接關係
* 繼承自 `Serializable`，可自行進行序列化。
* 內部代碼涵蓋
  * `updatePositions(self)`：更新有連結到的連結點
  * `remove_from_sockets(self)`：判斷移除連結點
  * `remove`：移除自身相關元件後，間接移除自身元件
---
