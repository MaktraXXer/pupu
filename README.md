Sub Calculate_All_PF()

    Dim ws As Worksheet
    Dim tech As Worksheet
    Dim params As Variant
    Dim i As Long
    Dim pf As Long
    Dim destCol As Long
    Dim goalResult As Boolean
    Dim groupName As String
    Dim startL1 As Double
    Dim oldCalc As XlCalculation
    Dim oldScreen As Boolean
    Dim errText As String

    Const Tolerance As Double = 0.000001

    oldCalc = Application.Calculation
    oldScreen = Application.ScreenUpdating

    On Error GoTo ErrorHandler

    Set ws = ThisWorkbook.Worksheets("Госы две ставки, субсидия 15лет")
    Set tech = ThisWorkbook.Worksheets("Файл с техническим результатом")

    params = tech.Range("X1:AC7").Value2
    startL1 = ws.Range("L1").Value2

    Application.ScreenUpdating = False
    Application.Calculation = xlCalculationAutomatic

    ws.Activate

    ' Проверяем целевую ячейку
    If Not ws.Range("M2").HasFormula Then
        Err.Raise 1001, , "В M2 должна быть формула"
    End If

    ' 0 = не ПФ, 1 = ПФ
    For pf = 0 To 1

        For i = 1 To 6

            ' 1. Подставляем параметры
            ws.Range("C2").Value2 = params(1, i)
            ws.Range("D2").Value2 = params(2, i)

            If pf = 0 Then

                groupName = "не ПФ"

                ws.Range("H1").Value2 = params(4, i)
                ws.Range("D5").Value2 = params(6, i)

                ' Столбцы D:I
                destCol = i + 3

            Else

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

            ' Начальное значение для подбора
            ws.Range("L1").Value2 = startL1

            ' 2. Пересчитываем формулы
            Application.Calculate

            Do While Application.CalculationState <> xlDone
                DoEvents
            Loop

            ' 3. Подбираем L1, чтобы M2 = 0
            ws.Activate

            goalResult = ws.Range("M2").GoalSeek( _
                Goal:=0, _
                ChangingCell:=ws.Range("L1"))

            ' 4. Пересчитываем формулы после подбора
            Application.Calculate

            Do While Application.CalculationState <> xlDone
                DoEvents
            Loop

            ' 5. Проверяем результат
            If IsError(ws.Range("M2").Value2) Then
                Err.Raise 1002, , "Ошибка в M2"
            End If

            If Not IsNumeric(ws.Range("M2").Value2) Then
                Err.Raise 1003, , "M2 не содержит число"
            End If

            If Abs(ws.Range("M2").Value2) > Tolerance Then
                Err.Raise 1004, , _
                    "Не удалось обнулить M2. " & _
                    "Значение M2: " & ws.Range("M2").Value2
            End If

            ' 6. Сохраняем результаты значениями
            tech.Cells(2, destCol).Resize(10, 1).Value2 = _
                tech.Range("R2:R11").Value2

            Debug.Print groupName, _
                        Format(params(1, i), "0.00%"), _
                        "L1=" & ws.Range("L1").Value2, _
                        "M2=" & ws.Range("M2").Value2

        Next i

    Next pf

    Application.Calculation = oldCalc
    Application.ScreenUpdating = oldScreen
    Application.StatusBar = False

    tech.Activate

    MsgBox "Все 12 расчетов успешно выполнены!", vbInformation

    Exit Sub

ErrorHandler:

    errText = Err.Description

    Application.Calculation = oldCalc
    Application.ScreenUpdating = oldScreen
    Application.StatusBar = False

    MsgBox "Ошибка: " & errText & vbCrLf & _
           "Группа: " & groupName & vbCrLf & _
           "Номер сценария: " & i, vbCritical

End Sub
