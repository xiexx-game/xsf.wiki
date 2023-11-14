### UI树结构
- UIRoot UI的根节点，永不释放
  - Root 所有UI预制体都是挂载在这个节点下
  - Camera
 
### 分辨率适配方案
    
   <img width="625" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/4878fe43-3ea7-4a38-b8d6-13c8e673da43">

  - 首先是采用了UGUI的相机模式，默认使用的是正交相机
  - 设计分辨率默认是1920 x 1080，美术的设计可以在这个分辨率下作图，当然你也可以根据项目实际需求进行修改
  - 缩放模式使用的是Expand，这样的好处是，不管在16:9还是在2:1下都是不错的选择，唯独在4:3下有一些界面需要拉高才能铺满整个屏幕。
   <img width="400" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/4a77b860-8148-4292-bde5-d1a835b821e4">
   <img width="400" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/e8c79239-f399-467e-8e9e-70ecc8d8beac">
   <img width="400" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/07e59f5e-f3f9-42b5-be59-95f42bbbe901">

### UI制作流程
- 首先点击XSFTools/创建UI场景，在弹出的窗口中输入UI的名字，再点击Create按钮
   
  <img width="290" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/b04645fd-73a7-4695-8a0c-fe9487cef827">
  <img width="281" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/d6027431-5970-4c0f-ba6f-3abd57237f72">

- UI场景会创建在目录Assets/Editor/UI/Scenes下，并打开
  
  <img width="328" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/87823f43-247c-4c31-baa5-b3dea64115ba">

- UI场景默认创建好了UI树结构，你只需要在UIPanel节点下创建你的UI内容即可。

  <img width="301" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/4cb7cda0-0503-4d19-a249-7ccefe4e8b45">

- 工具按钮
  - 在Scene视图下，左侧有三个按钮
     - Export 导出UI预制体到Assets/UI/Prefabs目录下，该目录默认是Addressable的组
     - Add Export Node 添加需要导出的UI节点
     - Open Main Scene 快速打开主场景Assets/Scenes/Main.unity

### 导出UI节点
- 当你选中左侧一个UI节点，点击Add Export Node后，工具会在该节点上添加一个UI Export Node脚本，当点击Export按钮后，会自动根据这个脚本的设置参数生成UI代码
    
   <img width="639" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/ae9a0a6b-ae22-4106-8d57-9ecd9d92791e">
   
   - Node Name 代码中变量名称
   - Export Class 选择导出的类
   - Need Click Event 当勾选后，可以自动生成点击事件按钮，仅对Export Class为GameObject有效
   - Code Describe 代码中变量注释

- 上述示例图中导出的代码会是这样，UI代码文件也会自动生成，路径为Assets/Scripts/UI/UITest2.cs

   <img width="798" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/3ebb9c42-3c59-40ce-80e7-0cbab910264c">

  - 不需要担心的是，UIExportNode在UI导出时会自动移除。而在UI场景中是一直都在的，这样可以方便你反复编辑并导出，
  - 一个节点上可以挂载多个脚本，导出不同的变量，并会自动修改UI代码，前提是你不能删除UI代码中的占位串UI_PROP_START和UI_PROP_END

### UIRaycastRect
在UIPanel节点上会自动挂载UIRaycastRect，这个脚本是用来显示UI节点里所有勾选了Raycast Target的图片，建议是没有点击事件的图片都关闭，这样有利于提高一些效率，这个脚本在导出UI时也会自动移除

### UIBase类
  - 框架中所有UI类，都继承了UIBase，其中一些重要的可重载的方法如下
     - OnInit() UI初始化
     - OnHide() UI隐藏时被调用
     - OnShow() UI显示时被调用
     - OnClose() UI关闭时被调用
     - OnRefresh(uint nFreshID, object data) UI刷新事件
     - OnUpdate() 逐帧更新
  - UI中我采用了一个Refresh异步刷新机制，就是说每个UI的更新都是自己控制，外部刷新UI，只能通过调用UIBase的Refresh(uint nRefreshID, object data)函数来通知UI刷新，这是异步的。UI收到事件后，会在下一帧调用UI的OnRefresh函数
  - Assets/Scripts/UI/UIRefreshID.cs文件中定义了所有刷新事件ID，你可以根据需要进行扩展

### UI管理
   - Assets/XSF/UI/XSFUI.cs 文件中封装了一个基础的UI管理框架，仅仅是按照打开前后来控制UI的层级，你可以根据项目实际需要进行扩展
   - 当然，在有需要的时候，你也可以重写UIBase中的SortingLayerName来根据Layer调整UI层级关系










 