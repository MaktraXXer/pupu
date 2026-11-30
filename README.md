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

    Set ws = ThisWorkbook.Worksheets("Госы две ставки, субсидия 15лет")
    Set tech = ThisWorkbook.Worksheets("Файл с техническим результатом")

    params = tech.Range("X1:AC7").Value2
    startL1 = ws.Range("L1").Value2

    oldCalc = Application.Calculation

    On Error GoTo ErrorHandler

    Application.ScreenUpdating = False
    Application.Calculation = xlCalculationAutomatic

    ' 0 = не ПФ, 1 = ПФ
    For pf = 0 To 1

        For i = 1 To 6

            ' Общие параметры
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
            Application.CalculateFull
            Do While Application.CalculationState <> xlDone
                DoEvents
            Loop

            ' Настройка Solver
            Application.Run "Solver.xlam!SolverReset"

            Application.Run "Solver.xlam!SolverOk", _
                "$M$2", 3, 0, "$L$1", 1

            ' Запуск без диалогового окна
            solverResult = Application.Run( _
                "Solver.xlam!SolverSolve", True)

            ' Сохраняем найденное решение
            Application.Run "Solver.xlam!SolverFinish", 1

            Application.Calculate

            ' Проверяем результат Solver
            If IsError(ws.Range("M2").Value2) Then
                Err.Raise 1001, , "Ошибка в ячейке M2"
            End If

            If Abs(ws.Range("M2").Value2) > 0.000001 Then
                Err.Raise 1002, , _
                    "Solver не смог обнулить M2. Код: " & solverResult
            End If

            ' Переносим только значения R2:R11
            tech.Cells(2, destCol).Resize(10, 1).Value2 = _
                tech.Range("R2:R11").Value2

        Next i

    Next pf

    Application.Calculation = oldCalc
    Application.ScreenUpdating = True
    Application.StatusBar = False

    tech.Activate

    MsgBox "Все 12 расчетов успешно выполнены!", vbInformation

    Exit Sub

ErrorHandler:

    Application.Calculation = oldCalc
    Application.ScreenUpdating = True
    Application.StatusBar = False

    MsgBox "Ошибка: " & Err.Description & vbCrLf & _
           "Группа: " & groupName & vbCrLf & _
           "Номер сценария: " & i, vbCritical

End Sub
