' 3-4. Подбор с повторными попытками

For attempt = 1 To 3

    goalResult = ws.Range("M2").GoalSeek( _
        Goal:=0, _
        ChangingCell:=ws.Range("L1"))

    Application.Calculate

    Do While Application.CalculationState <> xlDone
        DoEvents
    Loop

    If IsError(ws.Range("M2").Value2) Then Exit For

    If IsNumeric(ws.Range("M2").Value2) Then
        If Abs(ws.Range("M2").Value2) <= Tolerance Then
            Exit For
        End If
    End If

Next attempt
