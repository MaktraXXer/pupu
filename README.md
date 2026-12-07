Option Explicit

Sub calc_matrix_with_montecarlo_fast_persist_v3_minfix()

    Dim wsG As Worksheet, wsUp As Worksheet
    Dim wsRun As Worksheet, wsIn As Worksheet

    Set wsG = Worksheets("График погашения")
    Set wsUp = Worksheets("MC uprfront")
    Set wsRun = Worksheets("MC running")
    Set wsIn = Worksheets("MC uprfront")

    Dim min_row As Long, max_row As Long
    Dim min_col As Long, max_col As Long

    min_row = CLng(wsG.Range("M5").Value2)
    max_row = CLng(wsG.Range("M6").Value2)
    min_col = CLng(wsG.Range("M7").Value2)
    max_col = CLng(wsG.Range("M8").Value2)

    If max_row < min_row Or max_col < min_col Then Exit Sub

    Dim startSc As Long, endSc As Long, nSc As Long

    startSc = CLng(wsG.Range("S5").Value2)
    endSc = CLng(wsG.Range("S6").Value2)

    nSc = endSc - startSc + 1

    If nSc <= 0 Then Exit Sub

    Dim nRow As Long, nCol As Long

    nRow = max_row - min_row + 1
    nCol = max_col - min_col + 1

    Const SKIP_FILLED_CELLS As Boolean = True
    Const DO_EVENTS_EVERY_N_NEW_CELLS As Long = 10

    Dim calcMode As XlCalculation
    Dim eventsState As Boolean
    Dim screenState As Boolean
    Dim statusBarState As Variant
    Dim displayStatusBarState As Boolean
    Dim calcBeforeSaveState As Boolean

    Dim errNum As Long
    Dim errMsg As String

    Dim oldB4 As Variant, oldB6 As Variant
    Dim oldD2 As Variant, oldS8 As Variant

    oldB4 = wsG.Range("B4").Value2
    oldB6 = wsG.Range("B6").Value2
    oldD2 = wsG.Range("D2").Value2
    oldS8 = wsG.Range("S8").Value2

    Dim rngB4 As Range, rngB6 As Range
    Dim rngD2 As Range, rngS8 As Range
    Dim rngB10 As Range, rngB11 As Range

    Set rngB4 = wsG.Range("B4")
    Set rngB6 = wsG.Range("B6")
    Set rngD2 = wsG.Range("D2")
    Set rngS8 = wsG.Range("S8")
    Set rngB10 = wsG.Range("B10")
    Set rngB11 = wsG.Range("B11")

    Dim arrDiscounts As Variant, arrTerms As Variant

    arrDiscounts = To2DArray( _
        wsIn.Range(wsIn.Cells(min_row, 2), _
                   wsIn.Cells(max_row, 2)).Value2)

    arrTerms = To2DArray( _
        wsIn.Range(wsIn.Cells(2, min_col), _
                   wsIn.Cells(2, max_col)).Value2)

    Dim i As Long, k As Long, sc As Long
    Dim rr As Long, cc As Long

    Dim rVal As Variant, tVal As Variant

    Dim sumUp As Double, sumRun As Double
    Dim avgUp As Double, avgRun As Double

    Dim savedCells As Long, skippedCells As Long

    savedCells = 0
    skippedCells = 0

    With Application

        screenState = .ScreenUpdating
        eventsState = .EnableEvents
        displayStatusBarState = .DisplayStatusBar
        statusBarState = .StatusBar
        calcMode = .Calculation
        calcBeforeSaveState = .CalculateBeforeSave

    End With

    On Error GoTo CLEANUP

    With Application

        .ScreenUpdating = False
        .EnableEvents = False
        .DisplayStatusBar = False
        .StatusBar = False
        .Calculation = xlCalculationManual
        .CalculateBeforeSave = False

    End With

    rngD2.Value2 = False

    For i = 1 To nRow

        rVal = arrDiscounts(i, 1)
        rngB4.Value2 = rVal

        For k = 1 To nCol

            rr = min_row + i - 1
            cc = min_col + k - 1

            If SKIP_FILLED_CELLS Then

                If Len(wsUp.Cells(rr, cc).Value2) > 0 _
                   And Len(wsRun.Cells(rr, cc).Value2) > 0 Then

                    skippedCells = skippedCells + 1

                    GoTo NextCell

                End If

            End If

            tVal = arrTerms(1, k)
            rngB6.Value2 = tVal

            sumUp = 0#
            sumRun = 0#

            For sc = startSc To endSc

                rngS8.Value2 = sc

                Application.Calculate

                sumUp = sumUp + CDbl(rngB10.Value2)
                sumRun = sumRun + CDbl(rngB11.Value2)

            Next sc

            avgUp = sumUp / nSc
            avgRun = sumRun / nSc

            wsUp.Cells(rr, cc).Value2 = avgUp
            wsRun.Cells(rr, cc).Value2 = avgRun

            savedCells = savedCells + 1

            If DO_EVENTS_EVERY_N_NEW_CELLS > 0 Then

                If (savedCells Mod DO_EVENTS_EVERY_N_NEW_CELLS) = 0 Then

                    DoEvents

                End If

            End If

NextCell:

        Next k

    Next i

CLEANUP:

    errNum = Err.Number
    errMsg = Err.Description

    On Error Resume Next

    rngB4.Value2 = oldB4
    rngB6.Value2 = oldB6
    rngD2.Value2 = oldD2
    rngS8.Value2 = oldS8

    With Application

        .Calculation = calcMode
        .CalculateBeforeSave = calcBeforeSaveState
        .EnableEvents = eventsState
        .StatusBar = statusBarState
        .DisplayStatusBar = displayStatusBarState
        .ScreenUpdating = screenState

    End With

    On Error GoTo 0

    If errNum <> 0 Then

        MsgBox "Ошибка: " & errMsg, vbExclamation

    Else

        MsgBox "Расчет MC-матрицы завершен. Новых ячеек посчитано: " & _
               savedCells & "; пропущено заполненных: " & _
               skippedCells, vbInformation

    End If

End Sub


Private Function To2DArray(ByVal v As Variant) As Variant

    Dim arr(1 To 1, 1 To 1) As Variant

    If IsArray(v) Then

        To2DArray = v

    Else

        arr(1, 1) = v
        To2DArray = arr

    End If

End Function
