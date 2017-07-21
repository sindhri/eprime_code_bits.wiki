```
If take_snapshots = True Then
	Set cnvs = Display.canvas
	cnvs.saveimage "picture_snapshots/snapshot" & CStr(snapshots_count) & ".jpg"
	snapshots_count = snapshots_count + 1
	Set cnvs = Nothing
End If
```