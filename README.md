Option Explicit

Sub calc_matrix_fast_safe()

    Dim wsG As Worksheet, wsU As Worksheet, wsR As Worksheet

    Set wsG = Worksheets("График погашения")
    Set wsU = Worksheets("matrix uprfont")
    Set wsR = Worksheets("matrix running")

    Dim min_row As Long, max_row As Long
    Dim min_col As Long, max_col As Long

    Dim nRow As Long, nCol As Long
    Dim i As Long, k As Long, rr As Long, cc As Long

    Dim calcMode As XlCalculation
    Dim eventsState As Boolean
    Dim screenState As Boolean
    Dim calcBeforeSaveState As Boolean
    Dim statusBarState As Variant

    Dim errNum As Long
    Dim errMsg As String

    min_row = wsG.Range("E5").Value
    max_row = wsG.Range("E6").Value
    min_col = wsG.Range("E7").Value
    max_col = wsG.Range("E8").Value

    nRow = max_row - min_row + 1
    nCol = max_col - min_col + 1

    If nRow <= 0 Or nCol <= 0 Then Exit Sub

    With Application

        screenState = .ScreenUpdating
        eventsState = .EnableEvents
        statusBarState = .StatusBar
        calcMode = .Calculation
        calcBeforeSaveState = .CalculateBeforeSave

    End With

    On Error GoTo CLEANUP

    With Application

        .ScreenUpdating = False
        .EnableEvents = False
        .StatusBar = "Matrix: подготовка..."
        .Calculation = xlCalculationManual
        .CalculateBeforeSave = False

    End With

    Dim arrUp() As Variant, arrRun() As Variant

    ReDim arrUp(1 To nRow, 1 To nCol)
    ReDim arrRun(1 To nRow, 1 To nCol)

    Dim rngB4 As Range, rngB6 As Range
    Dim rngUp As Range, rngRun As Range

    Set rngB4 = wsG.Range("B4")
    Set rngB6 = wsG.Range("B6")
    Set rngUp = wsG.Range("B10")
    Set rngRun = wsG.Range("B11")

    Dim rVal As Variant, tVal As Variant

    For i = min_row To max_row

        rr = i - min_row + 1
        rVal = wsU.Cells(i, 2).Value2

        For k = min_col To max_col

            cc = k - min_col + 1
            tVal = wsU.Cells(2, k).Value2

            rngB4.Value2 = rVal
            rngB6.Value2 = tVal

            Application.Calculate

            arrUp(rr, cc) = rngUp.Value2
            arrRun(rr, cc) = rngRun.Value2

        Next k

        If (rr Mod 5) = 0 Or rr = nRow Then

            Application.StatusBar = _
                "Matrix: " & rr & " / " & nRow

        End If

    Next i

    wsU.Range(wsU.Cells(min_row, min_col), _
              wsU.Cells(max_row, max_col)).Value2 = arrUp

    wsR.Range(wsR.Cells(min_row, min_col), _
              wsR.Cells(max_row, max_col)).Value2 = arrRun

CLEANUP:

    errNum = Err.Number
    errMsg = Err.Description

    On Error Resume Next

    Application.CutCopyMode = False

    With Application

        .Calculation = calcMode
        .CalculateBeforeSave = calcBeforeSaveState
        .EnableEvents = eventsState
        .StatusBar = statusBarState
        .ScreenUpdating = screenState

    End With

    On Error GoTo 0

    If errNum <> 0 Then

        MsgBox "Ошибка: " & errMsg, vbExclamation

    Else

        MsgBox "Расчет завершен", vbInformation

    End If

End Sub


