```
Sub HitTest3(Stimulus As slide, button_advance As String)

Mouse.ShowCursor True
'Mouse.SetCursorPos Display.XRes/2, Display.YRes/2

Dim strHit As String
Dim gotoNext As Boolean
Dim ClickSwitch As Boolean
Dim CursorPosition As point

ClickSwitch = False
gotoNext = False

Do
	If Mouse.Buttons And ebMouseButton1 And ClickSwitch = False Then		
		Mouse.GetCursorPos CursorPosition.X, CursorPosition.Y
		strHit = Stimulus.States("Default").HitTest(CursorPosition.X, CursorPosition.Y)
		ClickSwitch = True
		If strHit = button_advance Then gotoNext = True
	End If

	If (Mouse.Buttons And ebMouseButton1) Then
	Else
		ClickSwitch = False
	End If

Loop Until gotoNext = True
Mouse.ShowCursor False
sleep(100)
End Sub
```