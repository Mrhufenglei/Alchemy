# Alchemy

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/header.png" width="800"]

[![license](https://img.shields.io/badge/LICENSE-MIT-green.svg)](LICENSE)

[English](README.md) | 简体中文

## 概述

Alchemy 是一个基于特性（Attribute）的 Inspector 扩展库。

除了提供简单而强大的基于特性的编辑器扩展外，Alchemy 还能序列化 Unity 原生不支持的类型，例如字典、HashSet、可空值类型和元组，并让它们可以在 Inspector 中编辑。只需给目标类型加上相应的特性并标记为 `partial`，源代码生成器（Source Generator）就会自动生成所需的代码。与 Odin 不同，Alchemy 不需要继承专用的基类。

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-v2.0.png" width="800"]

v2.0 还新增了 EditorWindow 和 Hierarchy 扩展，可以方便地制作提升编辑器工作效率的工具。

## 功能

* 提供 30 多个用于扩展 Inspector 的特性
* 支持 SerializeReference，可以从下拉菜单中选择类型
* 可序列化更多类型，包括字典、HashSet、可空值类型和元组，并能在 Inspector 中编辑
* 使用特性创建 EditorWindow
* 提升 Hierarchy 的易用性
* 可以创建与 Alchemy 配合使用的自定义特性

## 安装

### 环境要求

* Unity 2021.2 或更高版本（使用序列化扩展时推荐 Unity 2022.1 或更高版本）
* Unity.Serialization 2.0 或更高版本（使用序列化扩展时需要）

### 安装步骤

1. 通过 Window > Package Manager 打开 Package Manager
2. 点击“+”按钮 > Add package from git URL
3. 输入以下 URL：

```
https://github.com/Mrhufenglei/Alchemy.git?path=/Alchemy/Assets/Alchemy
```

也可以打开 `Packages/manifest.json`，在 `dependencies` 中添加以下内容：

```json
{
    "dependencies": {
        "com.Mrhufenglei.alchemy": "https://github.com/Mrhufenglei/Alchemy.git?path=/Alchemy/Assets/Alchemy"
    }
}
```

## 文档

完整文档请见[这里](https://Mrhufenglei.github.io/Alchemy/)。

## 基本用法

给类的字段添加特性，即可自定义它们在 Inspector 中的显示方式。

```cs
using UnityEngine;
using UnityEngine.UIElements;
using Alchemy.Inspector;

public class AttributesExample : MonoBehaviour
{
    [LabelText("Custom Label")]
    public float foo;

    [HideLabel]
    public Vector3 bar;
    
    [AssetsOnly]
    public GameObject baz;

    [Title("Title")]
    [HelpBox("HelpBox", HelpBoxMessageType.Info)]
    [ReadOnly]
    public string message = "Read Only";
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-attributes-example.png" width="600"]

Alchemy 还提供了用于字段分组的特性。用斜杠 `/` 分隔分组名即可嵌套分组。

```cs
using UnityEngine;
using Alchemy.Inspector;

public class GroupAttributesExample : MonoBehaviour
{
    [FoldoutGroup("Foldout")]
    public int a;

    [FoldoutGroup("Foldout")]
    public int b;

    [FoldoutGroup("Foldout")]
    public int c;

    [TabGroup("Tab", "Tab1")]
    public int x;

    [TabGroup("Tab", "Tab2")]
    public string y;

    [TabGroup("Tab", "Tab3")]
    public Vector3 z;
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-group-1.png" width="600"]

给方法添加 `[Button]` 特性后，就可以在 Inspector 中执行该方法。

```cs
using System;
using System.Text;
using UnityEngine;
using Alchemy.Inspector;

[Serializable]
public sealed class Example
{
    public float foo;
    public Vector3 bar;
    public GameObject baz;
}

public class ButtonExample : MonoBehaviour
{
    [Button]
    public void Foo()
    {
        Debug.Log("Foo");
    }

    [Button]
    public void Foo(int parameter)
    {
        Debug.Log("Foo: " + parameter);
    }

    [Button]
    public void Foo(Example parameter)
    {
        var builder = new StringBuilder();
        builder.AppendLine();
        builder.Append("foo = ").AppendLine(parameter.foo.ToString());
        builder.Append("bar = ").AppendLine(parameter.bar.ToString());
        builder.Append("baz = ").Append(parameter.baz == null ? "Null" : parameter.baz.ToString());
        Debug.Log("Foo: " + builder.ToString());
    }
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-button.png" width="600"]

Alchemy 还提供了许多其他特性，完整列表请参阅[文档](https://Mrhufenglei.github.io/Alchemy/articles/en/inspector-extension-with-attributes.html)。

## 编辑接口和抽象类

Alchemy 支持 Unity 的 SerializeReference。添加 `[SerializeReference]` 特性后，就可以在 Inspector 中编辑接口和抽象类。

```cs
using System;
using UnityEngine;

public interface IExample { }

[Serializable]
public sealed class ExampleA : IExample
{
    public float alpha;
}

[Serializable]
public sealed class ExampleB : IExample
{
    public Vector3 beta;
}

[Serializable]
public sealed class ExampleC : IExample
{
    public GameObject gamma;
}

public class SerializeReferenceExample : MonoBehaviour
{
    [SerializeReference] public IExample Example;
    [SerializeReference] public IExample[] ExampleArray;
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-serialize-reference.png" width="600"]

接口和抽象类会按上图方式显示，你可以从下拉菜单中选择具体类型来创建实例。

详情请参阅 [SerializeReference](https://Mrhufenglei.github.io/Alchemy/articles/en/serialize-reference.html)。

## Hierarchy

Alchemy 提供了多项 Hierarchy 扩展功能。

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-hierarchy.png" width="600"]

### 开关与图标

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/gif-hierarchy-toggle.gif" width="600"]

可以在 Hierarchy 中为每个对象显示激活状态开关和组件图标。这些功能可在 Project Settings 中配置。

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-project-settings.png" width="600"]

### 装饰

通过 Create 菜单可以创建用于装饰 Hierarchy 的对象。

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-create-hierarchy-object.png" width="600"]

这些对象在构建时会被自动排除。如果它们有子对象，子对象会先解除父子关系，然后再删除装饰对象。
详情请参阅[装饰 Hierarchy](https://Mrhufenglei.github.io/Alchemy/articles/en/decorating-hierarchy.html)。

## AlchemyEditorWindow

继承 `AlchemyEditorWindow` 类（而不是 `EditorWindow`），就可以使用 Alchemy 的特性来创建编辑器窗口。

```cs
using System;
using System.Collections.Generic;
using UnityEditor;
using UnityEngine;
using UnityEngine.UIElements;
using Alchemy.Editor;
using Alchemy.Inspector;

public class EditorWindowExample : AlchemyEditorWindow
{
    [MenuItem("Window/Example")]
    static void Open()
    {
        var window = GetWindow<EditorWindowExample>("Example");
        window.Show();
    }
    
    [Serializable]
    [HorizontalGroup]
    public class DatabaseItem
    {
        [LabelWidth(30f)]
        public float foo;

        [LabelWidth(30f)]
        public Vector3 bar;
        
        [LabelWidth(30f)]
        public GameObject baz;
    }

    [ListViewSettings(ShowAlternatingRowBackgrounds = AlternatingRowBackground.All, ShowFoldoutHeader = false)]
    public List<DatabaseItem> items;

    [Button, HorizontalGroup]
    public void Button1() { }

    [Button, HorizontalGroup]
    public void Button2() { }

    [Button, HorizontalGroup]
    public void Button3() { }
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-editor-window.png" width="600"]

继承自 `AlchemyEditorWindow` 的窗口数据会以 JSON 格式保存在项目的 `ProjectSettings` 文件夹中。详情请参阅[保存编辑器窗口数据](https://Mrhufenglei.github.io/Alchemy/articles/en/saving-editor-window-data.html)。

## 使用序列化扩展

要编辑 Unity 原生无法序列化的类型（例如字典），请使用 `[AlchemySerialize]` 特性。

序列化扩展依赖 [Unity.Serialization](https://docs.unity3d.com/Packages/com.unity.serialization@3.1/manual/index.html) 包。另外，在 Unity 2022.1 之前的版本中，Unity.Serialization 基于反射的序列化可能无法在 AOT 环境下工作，详情请查看该包的手册。

下面的示例使用 Alchemy 的序列化扩展，让多种类型可以被序列化并在 Inspector 中编辑。

```cs
using System;
using System.Collections.Generic;
using UnityEngine;
using Alchemy.Serialization;

// 添加 [AlchemySerialize] 特性即可启用 Alchemy 的序列化扩展。
// 无论目标类型的基类是什么都可以使用，但目标类型必须是 partial，源代码生成器才能生成代码。
[AlchemySerialize]
public partial class AlchemySerializationExample : MonoBehaviour
{
    // 给目标字段添加 [AlchemySerializeField] 和 [NonSerialized] 特性。
    [AlchemySerializeField, NonSerialized]
    public HashSet<GameObject> hashset = new();

    [AlchemySerializeField, NonSerialized]
    public Dictionary<string, GameObject> dictionary = new();

    [AlchemySerializeField, NonSerialized]
    public (int, int) tuple;

    [AlchemySerializeField, NonSerialized]
    public Vector3? nullable = null;
}
```

[img src="https://github.com/Mrhufenglei/Alchemy/blob/main/docs/images/img-serialization-sample.png" width="600"]

序列化过程的技术细节请参阅文档中的 [Alchemy 序列化过程](https://Mrhufenglei.github.io/Alchemy/articles/en/alchemy-serialization-process.html)。

## 帮助

Unity 论坛：https://forum.unity.com/threads/released-alchemy-inspector-serialization-extensions.1523665/

## 许可证

[MIT License](LICENSE)
