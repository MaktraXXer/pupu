Sub Calculate_All_PF()

    Dim ws As Worksheet
    Dim tech As Worksheet
    Dim params As Variant
    Dim i As Long
    Dim pf As Long
    Dim destCol As Long
    Dim solverResult As Variant
    Dim groupName As String
    Dim startL1 As Double
    Dim oldCalc As XlCalculation
    Dim oldScreen As Boolean

    oldCalc = Application.Calculation
    oldScreen = Application.ScreenUpdating

    On Error GoTo ErrorHandler

    Set ws = ThisWorkbook.Worksheets("Госы две ставки, субсидия 15лет")
    Set tech = ThisWorkbook.Worksheets("Файл с техническим результатом")

    params = tech.Range("X1:AC7").Value2
    startL1 = ws.Range("L1").Value2

    Application.ScreenUpdating = False
    Application.Calculation = xlCalculationAutomatic

    ' 0 = не ПФ, 1 = ПФ
    For pf = 0 To 1

        For i = 1 To 6

            ' 1. Подстановка общих параметров
            ws.Range("C2").Value2 = params(1, i)
            ws.Range("D2").Value2 = params(2, i)

            If pf = 0 Then

                ' Не ПФ
                groupName = "не ПФ"

                ws.Range("H1").Value2 = params(4, i)
                ws.Range("D5").Value2 = params(6, i)

                ' Столбцы D:I
                destCol = i + 3

            Else

                ' ПФ
                groupName = "ПФ"

                ws.Range("H1").Value2 = params(5, i)
                ws.Range("D5").Value2 = params(7, i)

                ' Столбцы K:P
                destCol = i + 10

            End If

            Application.StatusBar = _
                groupName & " | Ставка: " & _
                Format(params(1, i), "0.00%") & _
                " | Расчет " & (pf * 6 + i) & " из 12"

            ' Начальное значение для Solver
            ws.Range("L1").Value2 = startL1

            ws.Activate

            ' 2. Полный пересчет Excel ПЕРЕД Solver
            Application.CalculateFull

            Do While Application.CalculationState <> xlDone
                DoEvents
            Loop

            ' 3. Настройка Solver
            Application.Run "Solver.xlam!SolverReset"

            Application.Run "Solver.xlam!SolverOk", _
                "$M$2", 3, 0, "$L$1", 1

            ' 4. Запуск Solver без диалогового окна
            solverResult = Application.Run( _
                "Solver.xlam!SolverSolve", True)

            ' 5. Сохранение найденного решения
            Application.Run "Solver.xlam!SolverFinish", 1

            ' 6. Полный пересчет Excel ПОСЛЕ Solver
            Application.CalculateFull

            Do While Application.CalculationState <> xlDone
                DoEvents
            Loop

            ' 7. Проверка результата Solver
            If IsError(ws.Range("M2").Value2) Then
                Err.Raise 1001, , "Ошибка в ячейке M2"
            End If

            If Not IsNumeric(ws.Range("M2").Value2) Then
                Err.Raise 1002, , "M2 не содержит число"
            End If

            If Abs(ws.Range("M2").Value2) > 0.000001 Then
                Err.Raise 1003, , _
                    "Solver не смог обнулить M2. Код: " & solverResult
            End If

            ' 8. Сохранение результатов только значениями
            tech.Cells(2, destCol).Resize(10, 1).Value2 = _
                tech.Range("R2:R11").Value2

        Next i

    Next pf

    Application.Calculation = oldCalc
    Application.ScreenUpdating = oldScreen
    Application.StatusBar = False

    tech.Activate

    MsgBox "Все 12 расчетов успешно выполнены!", vbInformation

    Exit Sub

ErrorHandler:

    Application.Calculation = oldCalc
    Application.ScreenUpdating = oldScreen
    Application.StatusBar = False

    MsgBox "Ошибка: " & Err.Description & vbCrLf & _
           "Группа: " & groupName & vbCrLf & _
           "Номер сценария: " & i, vbCritical

End Sub
