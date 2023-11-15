### 空图脚本
- Assets/XSF/UI/Component/EmptyImage.cs
- 有时候不需要显示图片，但是需要点击事件，可以用这个组件

### 全屏图片
- Assets/XSF/UI/Component/FullBgImage.cs
- 这是我在CSDN上找到的一个实现方法，觉得还是挺好用的，只要调好原始分辨率，它可以自动铺满整个屏幕

### 按名字切换图片
- Assets/XSF/UI/Component/UIImageSwitcher.cs
- 类似NGUI的换图模式，但是目前支持了单个图集内的换图，多个图集间的图片切换可以自行扩展

### 支持分辨率适配的2D相机
- Assets/XSF/Component/Camera2D.cs
- 这是根据屏幕的分辨率比例动态调整正交相机的size，可以保证2d内容全部在屏幕内，类似UI的Expand机制

<img width="800" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/b0a1ac45-2855-499e-a45f-7b848dfd4ee5">
<img width="800" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/7de75b09-0ea2-4e2b-a3fc-af4862936e0f">
<img width="800" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/487b82e1-176a-465b-81d5-380bfaa2d1a9">

