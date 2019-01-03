Here is an example of how to create a new window for the base graph view:
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;
using GraphProcessor;

public class DefaultGraphWindow : BaseGraphWindow
{
	// Add the window in the editor menu
	[MenuItem("Window/01_DefaultGraph")]
	public static BaseGraphWindow Open()
	{
		var graphWindow = GetWindow< DefaultGraphWindow >();

		graphWindow.Show();

		return graphWindow;
	}

	protected override void Initialize(BaseGraph graph)
	{
		// Set the window title
		titleContent = new GUIContent("Default Graph");

		// Here you can use the default BaseGraphView or a custom one (see section below)
		var graphView = new BaseGraphView();

		rootView.Add(graphView);
	}
}
```

In the `Initialize` function you assign the graph view to the root view of a window, you can then add more things on top of the graph (like a minimap: `graphView.Add(new MiniMapView(graphView));`).

### Customize graph view

Example of a custom graph view which override the default contextual menu:
```csharp
public class CustomContextMenuGraphView : BaseGraphView
{
	public override void BuildContextualMenu(ContextualMenuPopulateEvent evt)
	{
		evt.menu.AppendSeparator();
		
		// Add the "Hello World" menu item which print Hello World in the console
		evt.menu.AppendAction("Hello World",
			(e) => Debug.Log("Hello World"),
			DropdownMenu.MenuAction.AlwaysEnabled
		);

		base.BuildContextualMenu(evt);
	}
}
```
