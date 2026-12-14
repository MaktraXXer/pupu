Option Explicit

Sub sendControlling()

    Dim wb As Workbook

    Dim reportSheet As Worksheet
    Dim optSheet As Worksheet
    Dim liqUlSheet As Worksheet
    Dim floatSheet As Worksheet
    Dim formatSheet As Worksheet

    Dim OutApp As Object
    Dim OutMail As Object
    Dim wEditor As Object
    Dim wRange As Object

    Dim t As String
    Dim emailto As String
    Dim mainText As String
    Dim optText As String
    Dim optCur As String
    Dim liqDate As String

    Dim sendMain As Boolean
    Dim sendCNY As Boolean
    Dim sendUSD As Boolean
    Dim sendOptions As Boolean
    Dim sendLiqUL As Boolean
    Dim sendFloat As Boolean

    Dim anySelected As Boolean
    Dim firstBlock As Boolean

    Dim stage As String
    Dim errorText As String
    Dim oldScreenUpdating As Boolean

    On Error GoTo ErrorHandler

    oldScreenUpdating = Application.ScreenUpdating
    Application.ScreenUpdating = False

    Set wb = ThisWorkbook

    '========================
    ' Основные листы
    '========================

    stage = "Поиск основных листов"

    Set reportSheet = Ctl_FindSheet(wb, "Шаблон")

    Set formatSheet = Ctl_FindSheet(wb, _
        "Формат для отправок")

    '========================
    ' Дата
    '========================

    stage = "Проверка даты ЕТС"

    If Not IsDate(reportSheet.Range("B2").Value) Then

        Err.Raise vbObjectError + 2001, , _
            "Некорректная дата в B2 листа Шаблон"

    End If

    t = Format$(CDate(reportSheet.Range("B2").Value), "dd.mm.yyyy")

    '========================
    ' Чтение флагов
    '========================

    stage = "Чтение флагов"

    With formatSheet

        sendMain = Ctl_ReadFlag(.Range("AH10"))
        sendCNY = Ctl_ReadFlag(.Range("AK10"))
        sendUSD = Ctl_ReadFlag(.Range("AN10"))
        sendOptions = Ctl_ReadFlag(.Range("AH12"))
        sendLiqUL = Ctl_ReadFlag(.Range("AH14"))
        sendFloat = Ctl_ReadFlag(.Range("AL13"))

    End With

    anySelected = sendMain Or sendCNY Or sendUSD Or _
                  sendOptions Or sendLiqUL Or sendFloat

    firstBlock = True

    '========================
    ' Дополнительные листы
    '========================

    If sendOptions Then

        stage = "Поиск листа опций ФЛ FIX"

        Set optSheet = Ctl_FindSheet(wb, _
            "Опции вклады ФЛ в любой валюте")

        optCur = Trim$(CStr(optSheet.Range("B1").Value))

    End If

    If sendFloat Then

        stage = "Поиск листа надбавок ФЛ FLOAT"

        Set floatSheet = Ctl_FindSheet(wb, _
            "Надбавки ФЛ float rub")

    End If

    If sendLiqUL Then

        stage = "Поиск листа ликвидности ЮЛ"

        Set liqUlSheet = Ctl_FindSheet(wb, _
            "Ставка ликвидности депозиты ЮЛ")

        stage = "Проверка даты ставок ЮЛ"

        If Not IsDate(liqUlSheet.Range("B2").Value) Then

            Err.Raise vbObjectError + 2002, , _
                "Некорректная дата в B2 листа ликвидности ЮЛ"

        End If

        liqDate = Format$(CDate(liqUlSheet.Range("B2").Value), _
                         "dd.mm.yyyy")

    End If

    '========================
    ' Основной текст
    '========================

    mainText = "Роман, добрый день!" & vbCr & _
               "Прикрепляю ставки на " & t & "."

    If Not anySelected Then

        mainText = mainText & vbCr & _
            "Платы за ликвидность по пассивам ФЛ и ЮЛ, " & _
            "а также платы за опциональность - сегодня не поменяются"

    End If

    '========================
    ' Outlook
    '========================

    stage = "Создание письма Outlook"

    Set OutApp = CreateObject("Outlook.Application")
    Set OutMail = OutApp.CreateItem(0)

    emailto = "roman.alekhin@domrf.ru;" & _
              "aleksandr.lavrinenko@domrf.ru;" & _
              "alina.borisova@domrf.ru"

    With OutMail

        .To = emailto

        .CC = "olga.karnaukhova@domrf.ru;" & _
              "rustam.garafiev@domrf.ru;" & _
              "aleksandr.s.gusev@domrf.ru;" & _
              "mark.makhmudov@domrf.ru"

        .Subject = "ЕТС на " & t

        .Display

    End With

    stage = "Получение редактора письма"

    Set wEditor = OutMail.GetInspector.WordEditor

    Set wRange = wEditor.Range(0, 0)

    '========================
    ' Приветствие
    '========================

    wRange.InsertAfter mainText & vbCr & vbCr
    wRange.Collapse 0

    '========================
    ' 1. RUB FIX — AH10
    '========================

    If sendMain Then

        stage = "Вставка таблицы RUB"

        Ctl_AppendBlock wRange, _
            reportSheet.Range("AP43:AY44"), _
            "установить следующие доплаты за ликвидность " & _
            "по безопциональным вкладам ФЛ в рублях " & _
            "с фиксированной ставкой (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 2. CNY — AK10
    '========================

    If sendCNY Then

        stage = "Вставка таблицы CNY"

        Ctl_AppendBlock wRange, _
            reportSheet.Range("BB43:BK44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в юанях (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 3. USD — AN10
    '========================

    If sendUSD Then

        stage = "Вставка таблицы USD"

        Ctl_AppendBlock wRange, _
            reportSheet.Range("BM43:BV44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в долларах США (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 4. Опции ФЛ FIX — AH12
    '========================

    If sendOptions Then

        stage = "Вставка таблицы опций ФЛ FIX"

        optText = "установить платы за опции по вкладам ФЛ " & _
                  "с фиксированной ставкой"

        If optCur <> "" Then

            optText = optText & " в валюте " & optCur

        End If

        optText = optText & " (см. таблицу ниже):"

        Ctl_AppendBlock wRange, _
            optSheet.Range("A5:J7"), _
            optText, _
            firstBlock

    End If

    '========================
    ' 5. Компоненты ФЛ FLOAT — AL13
    '========================

    If sendFloat Then

        stage = "Вставка таблицы ФЛ FLOAT"

        Ctl_AppendBlock wRange, _
            floatSheet.Range("A5:K8"), _
            "изменить компоненты трансфертного ценообразования " & _
            "вкладов ФЛ с плавающей ставкой (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 6. Ликвидность ЮЛ/ФО — AH14
    '========================

    If sendLiqUL Then

        stage = "Вставка таблицы ликвидности ЮЛ FIX/FLOAT"

        Ctl_AppendBlock wRange, _
            liqUlSheet.Range("A5:R13"), _
            "установить с " & liqDate & _
            " следующие платы за ликвидность депозитов ЮЛ/ФО " & _
            "в зависимости от типа процентной ставки " & _
            "(фиксированная/плавающая) и наличия права " & _
            "досрочного расторжения/НСО (см. таблицу ниже):", _
            firstBlock

    End If

    GoTo Cleanup

ErrorHandler:

    errorText = "Ошибка №" & Err.Number & ": " & _
                Err.Description & vbCrLf & _
                "Этап: " & stage

Cleanup:

    On Error Resume Next

    Application.CutCopyMode = False
    Application.ScreenUpdating = oldScreenUpdating

    Set reportSheet = Nothing
    Set optSheet = Nothing
    Set liqUlSheet = Nothing
    Set floatSheet = Nothing
    Set formatSheet = Nothing

    Set wRange = Nothing
    Set wEditor = Nothing
    Set OutMail = Nothing
    Set OutApp = Nothing
    Set wb = Nothing

    On Error GoTo 0

    If Len(errorText) > 0 Then

        MsgBox errorText, vbCritical

    End If

End Sub


Private Sub Ctl_AppendBlock( _
    ByVal wRange As Object, _
    ByVal tableRange As Range, _
    ByVal blockText As String, _
    ByRef firstBlock As Boolean)

    Dim prefix As String
    Dim endPos As Long
    Dim tableEnd As Long

    If firstBlock Then

        prefix = "Прошу "

    Else

        prefix = "Также прошу "

    End If

    wRange.InsertAfter prefix & blockText & vbCr
    wRange.Collapse 0

    tableRange.Copy

    wRange.Paste

    endPos = wRange.End

    If wRange.Tables.Count > 0 Then

        tableEnd = wRange.Tables(wRange.Tables.Count).Range.End

        If tableEnd > endPos Then

            endPos = tableEnd

        End If

    End If

    wRange.SetRange endPos, endPos

    wRange.InsertAfter vbCr & vbCr
    wRange.Collapse 0

    firstBlock = False

End Sub


Private Function Ctl_ReadFlag( _
    ByVal cell As Range) As Boolean

    Dim v As Variant

    On Error GoTo BadFlag

    v = cell.Value

    If IsError(v) Then GoTo BadFlag

    If Len(Trim$(CStr(v))) = 0 Then

        Ctl_ReadFlag = False

    Else

        Ctl_ReadFlag = CBool(v)

    End If

    Exit Function

BadFlag:

    On Error GoTo 0

    Err.Raise vbObjectError + 2010, , _
        "Некорректное значение флажка " & cell.Address

End Function


Private Function Ctl_FindSheet( _
    ByVal wb As Workbook, _
    ByVal sheetName As String) As Worksheet

    Dim ws As Worksheet
    Dim matched As Worksheet
    Dim matches As Long
    Dim sheetList As String

    For Each ws In wb.Worksheets

        If StrComp(ws.Name, sheetName, vbTextCompare) = 0 Then

            Set Ctl_FindSheet = ws
            Exit Function

        End If

        If Ctl_NormalizeName(ws.Name) = _
           Ctl_NormalizeName(sheetName) Then

            matches = matches + 1
            Set matched = ws

        End If

        sheetList = sheetList & vbCrLf & ws.Name

    Next ws

    If matches = 1 Then

        Set Ctl_FindSheet = matched

    ElseIf matches > 1 Then

        Err.Raise 9, , _
            "Найдено несколько подходящих листов: " & sheetName

    Else

        Err.Raise 9, , _
            "Не найден лист: " & sheetName & _
            vbCrLf & "Книга: " & wb.Name & _
            vbCrLf & "Доступные листы:" & sheetList

    End If

End Function


Private Function Ctl_NormalizeName( _
    ByVal s As String) As String

    s = LCase$(s)
    s = Replace(s, " ", "")
    s = Replace(s, ChrW(160), "")
    s = Replace(s, ChrW(8239), "")
    s = Replace(s, vbTab, "")

    Ctl_NormalizeName = s

End Function
