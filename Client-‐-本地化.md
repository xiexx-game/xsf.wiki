### 配置
- 本地化默认配置是config/Language【中文】.xlsx
- 其他语言的配置统一是在Language后加上语言后缀，后缀规则可以在这里定制化 Assets/XSF/XSFLocalization.cs，你可以根据实际需求进行修改

   <img width="656" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/1b2c7271-d332-4641-a056-5baa3921ae02">

- 在加载配置的时候，会根据当前所选择的语言来补充配置后缀，这也就意味着运行时只能是一种语言，我没有做运行时切换语言，所以可以像很多游戏一样，切换语言时需要重启APP，你也可以根据需求进行扩展。
    
   <img width="781" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/690eabf1-c390-4c3b-bb59-e42b77d62ff4">

### UI文本本地化脚本
- 我封装了一个基于TMPPro的本地化脚本`UILocalizationTMP`，在UI编辑时，填上文本key，点击按钮`Update Local Text`就可以预览多语言文本内容。
- 同时，你还可以通过菜单（XSFTools/设置本地化）来切换当前语言
- 依照这个原理，基于Addressable资源管理，理论上你也可以实现不同语言切换不同的图片和声音或者其他资源，有需要的可以自行扩展

<img width="635" alt="image" src="https://github.com/xiexx-game/xsf/assets/6269569/a195a762-3e24-499b-89ca-27eba6faf90e">


### 相关文件
- Assets/XSF/XSFLocalization.cs
- Assets/Scripts/Schema/SchemaLanguage.cs
- Assets/XSF/UI/Component/UILocalizationTMP.cs