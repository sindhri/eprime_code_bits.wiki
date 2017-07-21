
```
Dim a0 As slidetext
Dim a1 As slidetext
Dim a2 As slidetext
Dim a3 As slidetext
Dim a4 As slidetext
Dim a5 As slidetext
Dim a6 As slidetext
Dim a7 As slidetext
Dim a8 As slidetext
Dim a9 As slidetext

shift = 100


If need_to_shift = True Then

Set pumped_value = CSlideText(current_slide.States.Item("Default").Objects("pumped"))
Set a0 = CSlideText(current_slide.States.Item("Default").Objects("a0"))
Set a1 = CSlideText(current_slide.States.Item("Default").Objects("a1"))
Set a2 = CSlideText(current_slide.States.Item("Default").Objects("a2"))
Set a3 = CSlideText(current_slide.States.Item("Default").Objects("a3"))
Set a4 = CSlideText(current_slide.States.Item("Default").Objects("a4"))
Set a5 = CSlideText(current_slide.States.Item("Default").Objects("a5"))
Set a6 = CSlideText(current_slide.States.Item("Default").Objects("a6"))
Set a7 = CSlideText(current_slide.States.Item("Default").Objects("a7"))
Set a8 = CSlideText(current_slide.States.Item("Default").Objects("a8"))
Set a9 = CSlideText(current_slide.States.Item("Default").Objects("a9"))

pumped_value.x = 287
a0.x = 304
a1.x = 328
a2.x = 338
a3.x = 328
a4.x = 304
a5.x = 268
a6.x = 244
a7.x = 232
a8.x = 244
a9.x = 268


pumped_value.x = pumped_value.x - shift
If choosePump_selected = True Then
	pumped_value.text = ""
Else
	pumped_value.text = pumped
End If

a0.x = a0.x - shift
a1.x = a1.x - shift
a2.x = a2.x - shift
a3.x = a3.x - shift
a4.x = a4.x - shift
a5.x = a5.x - shift
a6.x = a6.x - shift
a7.x = a7.x - shift
a8.x = a8.x - shift
a9.x = a9.x - shift

Display.WaitforVerticalBlank

pumped_value.clear
pumped_value.draw
Display.WaitforVerticalBlank
a0.clear
a0.draw
Display.WaitforVerticalBlank
a1.clear
a1.draw
Display.WaitforVerticalBlank
a2.clear
a2.draw
Display.WaitforVerticalBlank
a3.clear
a3.draw
Display.WaitforVerticalBlank
a4.clear
a4.draw
Display.WaitforVerticalBlank
a5.clear
a5.draw
Display.WaitforVerticalBlank
a6.clear
a6.draw
Display.WaitforVerticalBlank
a7.clear
a7.draw
Display.WaitforVerticalBlank
a8.clear
a8.draw
Display.WaitforVerticalBlank
a9.clear
a9.draw

End If


If need_to_shift = True Then
	c.setAttrib "clearbuttonx", 180-shift
	c.setAttrib "pbuttonx", 285-shift
	c.setAttrib "balloonx", 274 - shift
Else
	c.setAttrib "clearbuttonx", 180
	c.setAttrib "pbuttonx", 285
	c.setAttrib "balloonx", 274
End If

If need_to_shift = True Then
	c.setAttrib "remainSignx", 281 - shift
	c.setAttrib "cuex", 281 - shift
Else
	c.setAttrib "remainSignx", 281
	c.setAttrib "cuex", 281
End If
```