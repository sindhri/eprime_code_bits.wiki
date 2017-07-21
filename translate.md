```
    Function translate_fillin_input(sentence As String) As String
	Dim result As String
	Dim m As Integer
	result = ""
	m = 1
	Dim found_match As Boolean

	While(m <= len(sentence))
		If Mid(sentence,m,1) <> "{" Then
			result = result & Mid(sentence, m, 1)
			m = m + 1
		Else
			found_match = False
			If Mid(sentence, m, 7) = "{SHIFT}" Or Mid(sentence, m, 7) = "{ENTER}" Then
'				Debug.print "shift or enter"
				m = m + 7
				found_match = True
			End If
			If Mid(sentence, m, 9) = "{CONTROL}" Then
				m = m + 9
				found_match = True
			End If
			If Mid(sentence, m, 9) = "{CAPLOCK}" Then
				m = m + 9
				found_match = True
			End If
			If Mid(sentence, m, 5) = "{TAB}" Or Mid(sentence, m, 5) = "{ALT}" Then
				m = m + 5
				found_match = True
			End If

			If Mid(sentence, m, 7) = "{SPACE}" Then 
'			Debug.print "space"
				result = result & " "
				m = m + 7
				found_match = True
			End If
			If Mid(sentence, m, 11) = "{BACKSPACE}" Then
'				Debug.print "backspace"
				result = Mid(result,1,len(result)-1)
				m = m + 11
				found_match = True
			End If
			If Mid(sentence, m+2, 1) = "}" Then 
				result = result & Mid(sentence, m+1, 1)
				m = m + 3
				found_match = True
			End If
			If found_match = False Then
				result = result & Mid(sentence, m, 1)
				m = m + 1
			End If

		End If

'		debug.print "current result is: " & result
	Wend
	translate_fillin_input = result
    End Function
```