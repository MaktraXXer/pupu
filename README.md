Option Explicit

Sub monte_carlo_fast_safe_optimized_v4()

    Dim ws As Worksheet

    Set ws = Worksheets("График погашения")

    Dim startIdx As Long, endIdx As Long, n As Long

    startIdx = CLng(ws.Range("S5").Value2)
    endIdx = CLng(ws.Range("S6").Value2)

    n = endIdx - startIdx + 1

    If n <= 0 Then Exit Sub

    Const SKIP_FILLED_SCENARIOS As Boolean = True
    Const WRITE_EVERY_N_SCENARIOS As Long = 25
    Const DO_EVENTS_EVERY_N_SCENARIOS As Long = 100

    Dim calcMode As XlCalculation
    Dim eventsState As Boolean
    Dim screenState As Boolean
    Dim statusBarState As Variant
    Dim displayStatusBarState As Boolean
    Dim calcBeforeSaveState As Boolean

    Dim errNum As Long
    Dim errMsg As String

    Dim oldD2 As Variant, oldS8 As Variant

    oldD2 = ws.Range("D2").Value2
    oldS8 = ws.Range("S8").Value2

    Dim rngD2 As Range, rngS8 As Range
    Dim rngB10 As Range, rngB11 As Range

    Set rngD2 = ws.Range("D2")
    Set rngS8 = ws.Range("S8")
    Set rngB10 = ws.Range("B10")
    Set rngB11 = ws.Range("B11")

    Dim outTopRow As Long, outBottomRow As Long

    outTopRow = 14 + startIdx
    outBottomRow = 14 + endIdx

    Dim outRange As Range

    Set outRange = ws.Range( _
        ws.Cells(outTopRow, 58), _
        ws.Cells(outBottomRow, 59))

    Dim outArr As Variant

    outArr = outRange.Value2

    Dim i As Long, idx As Long
    Dim skipCnt As Long, newCnt As Long

    skipCnt = 0
    newCnt = 0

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

    For i = startIdx To endIdx

        idx = i - startIdx + 1

        If SKIP_FILLED_SCENARIOS Then

            If Len(outArr(idx, 1)) > 0 _
               And Len(outArr(idx, 2)) > 0 Then

                skipCnt = skipCnt + 1

                GoTo NextScenario

            End If

        End If

        rngS8.Value2 = i

        Application.Calculate

        outArr(idx, 1) = rngB10.Value2
        outArr(idx, 2) = rngB11.Value2

        newCnt = newCnt + 1

        If (newCnt Mod WRITE_EVERY_N_SCENARIOS) = 0 Then

            outRange.Value2 = outArr

        End If

        If (i Mod DO_EVENTS_EVERY_N_SCENARIOS) = 0 Then

            DoEvents

        End If

NextScenario:

    Next i

    outRange.Value2 = outArr

CLEANUP:

    errNum = Err.Number
    errMsg = Err.Description

    On Error Resume Next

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

        MsgBox "Цикл по Монте-Карло завершен. Новых сценариев посчитано: " & _
               newCnt & "; пропущено заполненных: " & _
               skipCnt, vbInformation

    End If

End Sub
