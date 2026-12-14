Option Explicit

Sub ImportLiquidityRates_UL_V2()

    Const SHEET_NAME As String = "Ставка ликвидности депозиты ЮЛ"

    Dim ws As Worksheet
    Dim conn As Object

    Dim r As Long, col As Long, j As Long
    Dim termDays(5 To 18) As Long

    Dim isPdr As Long
    Dim isFinanceLcr As Long
    Dim isFloatRate As Long

    Dim seen(0 To 1, 0 To 1, 0 To 1) As Boolean

    Dim curCode As String
    Dim dtFrom As String
    Dim rateValue As Double

    Dim sql As String
    Dim valuesSQL As String
    Dim joinKey As String

    Dim recordCount As Long
    Dim stage As String
    Dim errorText As String
    Dim oldScreenUpdating As Boolean

    On Error GoTo ErrorHandler

    oldScreenUpdating = Application.ScreenUpdating
    Application.ScreenUpdating = False

    stage = "Поиск листа"

    Set ws = ThisWorkbook.Worksheets(SHEET_NAME)

    '========================
    ' Валюта и дата
    '========================

    stage = "Проверка валюты и даты"

    curCode = Trim$(CStr(ws.Range("B1").Value))

    Select Case curCode
        Case "810", "156", "840", "978"
        Case Else
            Err.Raise vbObjectError + 1001, , _
                "В B1 ожидается валюта 810/156/840/978"
    End Select

    If Not IsDate(ws.Range("B2").Value) Then
        Err.Raise vbObjectError + 1002, , _
            "Некорректная дата в B2"
    End If

    dtFrom = Format$(CDate(ws.Range("B2").Value), "yyyymmdd")

    '========================
    ' Проверка сроков E5:R5
    '========================

    stage = "Проверка сроков"

    For col = 5 To 18

        termDays(col) = ReadLiqV2Int( _
            ws.Cells(5, col), 1, 2147483647)

        For j = 5 To col - 1

            If termDays(col) = termDays(j) Then
                Err.Raise vbObjectError + 1003, , _
                    "Повторяющийся срок: " & termDays(col)
            End If

        Next j

    Next col

    '========================
    ' Чтение данных E6:R13
    '========================

    For r = 6 To 13

        stage = "Проверка признаков в строке " & r

        isPdr = ReadLiqV2Int(ws.Cells(r, 2), 0, 1)
        isFinanceLcr = ReadLiqV2Int(ws.Cells(r, 3), 0, 1)
        isFloatRate = ReadLiqV2Int(ws.Cells(r, 4), 0, 1)

        If seen(isPdr, isFinanceLcr, isFloatRate) Then

            Err.Raise vbObjectError + 1004, , _
                "Повторяющаяся комбинация признаков в строке " & r

        End If

        seen(isPdr, isFinanceLcr, isFloatRate) = True

        For col = 5 To 18

            stage = "Чтение ячейки " & ws.Cells(r, col).Address

            rateValue = ReadLiqV2Rate(ws.Cells(r, col))

            If Len(valuesSQL) > 0 Then
                valuesSQL = valuesSQL & ","
            End If

            valuesSQL = valuesSQL & "(" & _
                termDays(col) & "," & _
                isPdr & "," & _
                isFinanceLcr & "," & _
                isFloatRate & "," & _
                Trim$(Str$(rateValue)) & ")"

            recordCount = recordCount + 1

        Next col

    Next r

    If recordCount <> 112 Then

        Err.Raise vbObjectError + 1005, , _
            "Ожидается 112 записей. Получено: " & recordCount

    End If

    '========================
    ' Подключение
    '========================

    stage = "Подключение к ALM_TEST"

    Set conn = CreateObject("ADODB.Connection")

    conn.ConnectionString = _
        "Provider=SQLOLEDB;" & _
        "Data Source=trading-db.ahml1.ru;" & _
        "Initial Catalog=ALM_TEST;" & _
        "Integrated Security=SSPI;"

    conn.Open
    conn.CommandTimeout = 60

    '========================
    ' Формирование SQL-пакета
    '========================

    stage = "Формирование SQL"

    joinKey = "t.term=s.term " & _
              "AND t.IS_PDR=s.IS_PDR " & _
              "AND t.IS_FINANCE_LCR=s.IS_FINANCE_LCR " & _
              "AND t.IS_FLOATRATE=s.IS_FLOATRATE "

    sql = "SET NOCOUNT ON; SET XACT_ABORT ON; "

    sql = sql & "SET TRANSACTION ISOLATION LEVEL SERIALIZABLE; "
    sql = sql & "BEGIN TRY BEGIN TRAN; "

    sql = sql & "DECLARE @dt DATE=CONVERT(DATE,'" & dtFrom & "',112); "
    sql = sql & "DECLARE @cur CHAR(3)='" & curCode & "'; "
    sql = sql & "DECLARE @openEnd DATE=CONVERT(DATE,'44440101',112); "

    sql = sql & "IF @dt>@openEnd "
    sql = sql & "THROW 50020,N'Некорректная дата загрузки.',1; "

    ' Исходные данные Excel

    sql = sql & "DECLARE @src TABLE ("
    sql = sql & "term INT NOT NULL,"
    sql = sql & "IS_PDR INT NOT NULL,"
    sql = sql & "IS_FINANCE_LCR INT NOT NULL,"
    sql = sql & "IS_FLOATRATE INT NOT NULL,"
    sql = sql & "value FLOAT NOT NULL,"
    sql = sql & "PRIMARY KEY(term,IS_PDR,IS_FINANCE_LCR,IS_FLOATRATE)); "

    sql = sql & "INSERT INTO @src VALUES " & valuesSQL & "; "

    ' Проверка пересекающихся интервалов

    sql = sql & "IF EXISTS (SELECT 1 "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur "
    sql = sql & "AND @dt BETWEEN t.dt_from AND t.dt_to "
    sql = sql & "GROUP BY t.term,t.IS_PDR,"
    sql = sql & "t.IS_FINANCE_LCR,t.IS_FLOATRATE "
    sql = sql & "HAVING COUNT_BIG(*)>1) "
    sql = sql & "THROW 50021,N'Обнаружены пересекающиеся интервалы.',1; "

    ' Определение новых записей

    sql = sql & "DECLARE @new TABLE ("
    sql = sql & "term INT NOT NULL,"
    sql = sql & "IS_PDR INT NOT NULL,"
    sql = sql & "IS_FINANCE_LCR INT NOT NULL,"
    sql = sql & "IS_FLOATRATE INT NOT NULL,"
    sql = sql & "value FLOAT NOT NULL,"
    sql = sql & "dt_to DATE NOT NULL,"
    sql = sql & "PRIMARY KEY(term,IS_PDR,IS_FINANCE_LCR,IS_FLOATRATE)); "

    sql = sql & "INSERT INTO @new "
    sql = sql & "SELECT s.term,s.IS_PDR,s.IS_FINANCE_LCR,"
    sql = sql & "s.IS_FLOATRATE,s.value,"
    sql = sql & "ISNULL(DATEADD(DAY,-1,n.next_dt),@openEnd) "
    sql = sql & "FROM @src s "
    sql = sql & "OUTER APPLY ("
    sql = sql & "SELECT MIN(t.dt_from) AS next_dt "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "WHERE " & joinKey
    sql = sql & "AND t.cur=@cur AND t.dt_from>@dt) n "
    sql = sql & "WHERE NOT EXISTS ("
    sql = sql & "SELECT 1 FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "WHERE " & joinKey
    sql = sql & "AND t.cur=@cur AND t.dt_from=@dt); "

    ' Обновление записей на существующую дату

    sql = sql & "UPDATE t SET "
    sql = sql & "value=s.value,load_dt=GETDATE() "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur AND t.dt_from=@dt; "

    ' Закрытие предыдущих периодов только для новых записей

    sql = sql & "UPDATE t SET dt_to=DATEADD(DAY,-1,@dt) "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @new s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur "
    sql = sql & "AND t.dt_from<@dt AND t.dt_to>=@dt; "

    ' Добавление новых записей

    sql = sql & "INSERT INTO alm_history.liquidity_rates_v2 ("
    sql = sql & "dt_from,dt_to,term,cur,IS_PDR,"
    sql = sql & "IS_FINANCE_LCR,IS_FLOATRATE,value,load_dt) "

    sql = sql & "SELECT @dt,s.dt_to,s.term,@cur,s.IS_PDR,"
    sql = sql & "s.IS_FINANCE_LCR,s.IS_FLOATRATE,s.value,GETDATE() "
    sql = sql & "FROM @new s; "

    ' Итоговая проверка

    sql = sql & "IF (SELECT COUNT_BIG(*) "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur AND t.dt_from=@dt) "
    sql = sql & "<>(SELECT COUNT_BIG(*) FROM @src) "
    sql = sql & "THROW 50022,N'Не совпадает количество записей.',1; "

    sql = sql & "COMMIT TRAN; END TRY "
    sql = sql & "BEGIN CATCH "
    sql = sql & "IF XACT_STATE()<>0 ROLLBACK TRAN; "
    sql = sql & "THROW; END CATCH;"

    '========================
    ' Выполнение
    '========================

    stage = "Загрузка в liquidity_rates_v2"

    conn.Execute sql

    GoTo Cleanup

ErrorHandler:

    errorText = "Ошибка №" & Err.Number & ": " & _
                Err.Description & vbCrLf & _
                "Этап: " & stage

Cleanup:

    On Error Resume Next

    If Not conn Is Nothing Then
        If conn.State <> 0 Then conn.Close
    End If

    Set conn = Nothing
    Set ws = Nothing

    Application.ScreenUpdating = oldScreenUpdating

    On Error GoTo 0

    If Len(errorText) > 0 Then

        MsgBox errorText, vbCritical

    Else

        MsgBox "liquidity_rates_v2 успешно импортированы!" & _
               vbCrLf & "Загружено записей: " & recordCount, _
               vbInformation

    End If

End Sub


Private Function ReadLiqV2Int( _
    ByVal cell As Range, _
    ByVal minValue As Long, _
    ByVal maxValue As Long) As Long

    Dim v As Variant
    Dim d As Double

    v = cell.Value2

    If IsError(v) Then GoTo BadValue
    If Len(Trim$(CStr(v))) = 0 Then GoTo BadValue
    If Not IsNumeric(v) Then GoTo BadValue

    d = CDbl(v)

    If d <> Fix(d) Then GoTo BadValue
    If d < minValue Or d > maxValue Then GoTo BadValue

    ReadLiqV2Int = CLng(d)

    Exit Function

BadValue:

    Err.Raise vbObjectError + 1010, , _
        "Некорректное целое значение в " & cell.Address

End Function


Private Function ReadLiqV2Rate( _
    ByVal cell As Range) As Double

    Dim s As String

    On Error GoTo BadRate

    If IsError(cell.Value2) Then GoTo BadRate

    s = Trim$(cell.Text)

    s = Replace(s, " ", "")
    s = Replace(s, ChrW(160), "")
    s = Replace(s, ChrW(8239), "")
    s = Replace(s, ChrW(&H2212), "-")

    If Len(s) < 2 Then GoTo BadRate
    If Right$(s, 1) <> "%" Then GoTo BadRate

    s = Left$(s, Len(s) - 1)
    s = Replace(s, ",", ".")

    If Len(s) = 0 Then GoTo BadRate
    If InStr(s, "%") > 0 Then GoTo BadRate

    ReadLiqV2Rate = _
        Application.WorksheetFunction.NumberValue(s, ".", " ") / 100#

    Exit Function

BadRate:

    On Error GoTo 0

    Err.Raise vbObjectError + 1011, , _
        "Некорректная ставка в " & cell.Address & _
        ". Ожидается значение в процентах."

End Function

---------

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
    Dim sel As Object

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

    On Error GoTo ErrorHandler

    Application.ScreenUpdating = False

    Set wb = ActiveWorkbook

    stage = "Поиск основных листов"

    Set reportSheet = FindControllingSheet(wb, "Шаблон")
    Set formatSheet = FindControllingSheet(wb, "Формат для отправок")

    t = Format(reportSheet.Range("B2").Value, "DD.MM.YYYY")

    '========================
    ' Чтение флагов
    '========================

    stage = "Чтение флагов"

    With formatSheet

        sendMain = CBool(.Range("AH10").Value)
        sendCNY = CBool(.Range("AK10").Value)
        sendUSD = CBool(.Range("AN10").Value)
        sendOptions = CBool(.Range("AH12").Value)
        sendLiqUL = CBool(.Range("AH14").Value)
        sendFloat = CBool(.Range("AL13").Value)

    End With

    anySelected = sendMain Or sendCNY Or sendUSD Or _
                  sendOptions Or sendLiqUL Or sendFloat

    firstBlock = True

    '========================
    ' Поиск листов
    '========================

    stage = "Поиск дополнительных листов"

    If sendOptions Then

        Set optSheet = FindControllingSheet(wb, _
            "Опции вклады ФЛ в любой валюте")

    End If

    If sendLiqUL Then

        Set liqUlSheet = FindControllingSheet(wb, _
            "Ставка ликвидности депозиты ЮЛ")

    End If

    If sendFloat Then

        Set floatSheet = FindControllingSheet(wb, _
            "Надбавки ФЛ float rub")

    End If

    '========================
    ' Основной текст
    '========================

    mainText = "Роман, добрый день!" & vbCrLf & _
               "Прикрепляю ставки на " & t & "."

    If Not anySelected Then

        mainText = mainText & vbCrLf & _
            "Платы за ликвидность по пассивам ФЛ и ЮЛ, " & _
            "а также платы за опциональность - сегодня не поменяются"

    End If

    '========================
    ' Outlook
    '========================

    stage = "Создание письма Outlook"

    Set OutApp = CreateObject("Outlook.Application")
    Set OutMail = OutApp.CreateItem(0)

    emailto = "roman.alekhin@domrf.ru;aleksandr.lavrinenko@domrf.ru;alina.borisova@domrf.ru"

    With OutMail

        .To = emailto
        .CC = "olga.karnaukhova@domrf.ru; rustam.garafiev@domrf.ru; aleksandr.s.gusev@domrf.ru; mark.makhmudov@domrf.ru"
        .Subject = "ЕТС на " & t
        .Display

    End With

    Set wEditor = OutMail.GetInspector.WordEditor
    Set sel = wEditor.Application.Selection

    sel.TypeText mainText
    sel.TypeParagraph
    sel.TypeParagraph

    '========================
    ' RUB FIX
    '========================

    If sendMain Then

        stage = "Вставка таблицы RUB"

        AppendControllingBlock sel, _
            reportSheet.Range("AP43:AY44"), _
            "установить следующие доплаты за ликвидность " & _
            "по безопциональным вкладам ФЛ в рублях " & _
            "с фиксированной ставкой (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' CNY
    '========================

    If sendCNY Then

        stage = "Вставка таблицы CNY"

        AppendControllingBlock sel, _
            reportSheet.Range("BB43:BK44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в юанях (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' USD
    '========================

    If sendUSD Then

        stage = "Вставка таблицы USD"

        AppendControllingBlock sel, _
            reportSheet.Range("BM43:BV44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в долларах США (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' Опции ФЛ FIX
    '========================

    If sendOptions Then

        stage = "Вставка таблицы опций ФЛ FIX"

        optCur = Trim(CStr(optSheet.Range("B1").Value))

        optText = "установить платы за опции по вкладам ФЛ " & _
                  "с фиксированной ставкой"

        If optCur <> "" Then

            optText = optText & " в валюте " & optCur

        End If

        optText = optText & " (см. таблицу ниже):"

        AppendControllingBlock sel, _
            optSheet.Range("A5:J7"), _
            optText, firstBlock

    End If

    '========================
    ' Компоненты ФЛ FLOAT
    '========================

    If sendFloat Then

        stage = "Вставка таблицы ФЛ FLOAT"

        AppendControllingBlock sel, _
            floatSheet.Range("A5:K8"), _
            "изменить компоненты трансфертного ценообразования " & _
            "вкладов ФЛ с плавающей ставкой (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' Ликвидность ЮЛ/ФО
    ' FIX и FLOAT
    '========================

    If sendLiqUL Then

        stage = "Вставка таблицы ликвидности ЮЛ"

        liqDate = Trim(CStr(liqUlSheet.Range("B2").Value))

        AppendControllingBlock sel, _
            liqUlSheet.Range("A5:R13"), _
            "установить с " & liqDate & _
            " следующие платы за ликвидность депозитов ЮЛ/ФО " & _
            "в зависимости от типа процентной ставки " & _
            "(фиксированная/плавающая) и наличия права " & _
            "досрочного расторжения/НСО (см. таблицу ниже):", _
            firstBlock

    End If

Cleanup:

    Application.CutCopyMode = False
    Application.ScreenUpdating = True

    Set reportSheet = Nothing
    Set optSheet = Nothing
    Set liqUlSheet = Nothing
    Set floatSheet = Nothing
    Set formatSheet = Nothing
    Set OutApp = Nothing
    Set OutMail = Nothing
    Set wEditor = Nothing
    Set sel = Nothing

    Exit Sub

ErrorHandler:

    MsgBox "Ошибка №" & Err.Number & ": " & Err.Description & _
           vbCrLf & vbCrLf & "Этап: " & stage, vbCritical

    GoTo Cleanup

End Sub


Private Sub AppendControllingBlock( _
    ByVal sel As Object, _
    ByVal tableRange As Range, _
    ByVal blockText As String, _
    ByRef firstBlock As Boolean)

    If firstBlock Then

        sel.TypeText "Прошу " & blockText

    Else

        sel.TypeText "Также прошу " & blockText

    End If

    sel.TypeParagraph

    tableRange.Worksheet.Activate
    tableRange.Copy

    sel.Paste
    sel.Collapse 0
    sel.TypeParagraph
    sel.TypeParagraph

    firstBlock = False

End Sub


Private Function FindControllingSheet( _
    ByVal wb As Workbook, _
    ByVal sheetName As String) As Worksheet

    Dim ws As Worksheet
    Dim matched As Worksheet
    Dim sheetList As String

    For Each ws In wb.Worksheets

        If StrComp(ws.Name, sheetName, vbTextCompare) = 0 Then

            Set FindControllingSheet = ws

            Exit Function

        End If

    Next ws

    For Each ws In wb.Worksheets

        If NormalizeControllingName(ws.Name) = _
           NormalizeControllingName(sheetName) Then

            If Not matched Is Nothing Then

                Err.Raise 9, , _
                    "Найдено несколько подходящих листов: " & sheetName

            End If

            Set matched = ws

        End If

        sheetList = sheetList & vbCrLf & ws.Name

    Next ws

    If Not matched Is Nothing Then

        Set FindControllingSheet = matched

    Else

        Err.Raise 9, , _
            "Не найден лист: " & sheetName & _
            vbCrLf & "Книга: " & wb.Name & _
            vbCrLf & "Доступные листы:" & sheetList

    End If

End Function


Private Function NormalizeControllingName( _
    ByVal s As String) As String

    s = LCase$(s)
    s = Replace(s, " ", "")
    s = Replace(s, ChrW(160), "")
    s = Replace(s, ChrW(8239), "")
    s = Replace(s, vbTab, "")

    NormalizeControllingName = s

End Function
