Option Explicit

Sub fill_float_matrix()

    Dim wsSrc As Worksheet, wsCalc As Worksheet
    Dim lastRow As Long, i As Long, n As Long
    Dim calcMode As XlCalculation
    Dim eventsState As Boolean, screenState As Boolean
    Dim statusBarState As Variant
    Dim arrIn As Variant, arrOut() As Variant
    Dim errMsg As String

    Set wsSrc = ThisWorkbook.Worksheets("Таблица")
    Set wsCalc = ThisWorkbook.Worksheets("ТС флоат")

    lastRow = wsSrc.Cells(wsSrc.Rows.Count, "A").End(xlUp).Row

    If lastRow < 2 Then Exit Sub

    n = lastRow - 1

    arrIn = wsSrc.Range("A2:C" & lastRow).Value2
    ReDim arrOut(1 To n, 1 To 1)

    With Application

        calcMode = .Calculation
        eventsState = .EnableEvents
        screenState = .ScreenUpdating
        statusBarState = .StatusBar

    End With

    On Error GoTo CLEANUP

    With Application

        .ScreenUpdating = False
        .EnableEvents = False
        .Calculation = xlCalculationManual

    End With

    For i = 1 To n

        If Len(arrIn(i, 1)) > 0 And _
           Len(arrIn(i, 2)) > 0 And _
           Len(arrIn(i, 3)) > 0 Then

            wsCalc.Range("C2").Value2 = arrIn(i, 1)
            wsCalc.Range("A2").Value2 = arrIn(i, 2)
            wsCalc.Range("D2").Value2 = arrIn(i, 3)

            wsCalc.Calculate

            arrOut(i, 1) = wsCalc.Range("F2").Value2

        End If

        If i Mod 20 = 0 Or i = n Then
            Application.StatusBar = "ТС флоат: " & i & " / " & n
        End If

    Next i

    wsSrc.Range("D2:D" & lastRow).Value2 = arrOut

CLEANUP:

    If Err.Number <> 0 Then errMsg = Err.Description

    With Application

        .Calculation = calcMode
        .EnableEvents = eventsState
        .ScreenUpdating = screenState
        .StatusBar = statusBarState

    End With

    If Len(errMsg) > 0 Then
        MsgBox "Ошибка: " & errMsg, vbExclamation
    Else
        MsgBox "Заполнение таблицы завершено", vbInformation
    End If

End Sub
