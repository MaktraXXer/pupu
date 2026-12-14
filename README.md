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

    '========================
    ' Поиск листа
    '========================

    stage = "Поиск листа"

    Set ws = LiqUL_FindSheet(ThisWorkbook, SHEET_NAME)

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
    ' Проверка новой структуры
    '========================

    stage = "Проверка заголовков"

    If UCase$(Trim$(CStr(ws.Range("B5").Value))) <> "IS_PDR" Or _
       UCase$(Trim$(CStr(ws.Range("C5").Value))) <> "IS_FINANCE_LCR" Or _
       UCase$(Trim$(CStr(ws.Range("D5").Value))) <> "IS_FLOATRATE" Then

        Err.Raise vbObjectError + 1003, , _
            "В B5:D5 ожидаются IS_PDR, IS_FINANCE_LCR, IS_FLOATRATE"

    End If

    '========================
    ' Проверка сроков E5:R5
    '========================

    stage = "Проверка сроков"

    For col = 5 To 18

        termDays(col) = LiqUL_ReadInt( _
            ws.Cells(5, col), 1, 2147483647)

        For j = 5 To col - 1

            If termDays(col) = termDays(j) Then

                Err.Raise vbObjectError + 1004, , _
                    "Повторяющийся срок: " & termDays(col)

            End If

        Next j

    Next col

    '========================
    ' Чтение ставок E6:R13
    '========================

    For r = 6 To 13

        stage = "Проверка признаков в строке " & r

        isPdr = LiqUL_ReadInt(ws.Cells(r, 2), 0, 1)
        isFinanceLcr = LiqUL_ReadInt(ws.Cells(r, 3), 0, 1)
        isFloatRate = LiqUL_ReadInt(ws.Cells(r, 4), 0, 1)

        If seen(isPdr, isFinanceLcr, isFloatRate) Then

            Err.Raise vbObjectError + 1005, , _
                "Повторяющаяся комбинация признаков в строке " & r

        End If

        seen(isPdr, isFinanceLcr, isFloatRate) = True

        For col = 5 To 18

            stage = "Чтение ячейки " & ws.Cells(r, col).Address

            rateValue = LiqUL_ReadRate(ws.Cells(r, col))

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

        Err.Raise vbObjectError + 1006, , _
            "Ожидается 112 записей. Получено: " & recordCount

    End If

    '========================
    ' Подключение к БД
    '========================

    stage = "Подключение к ALM_TEST"

    Set conn = CreateObject("ADODB.Connection")

    conn.ConnectionString = _
        "Provider=SQLOLEDB;" & _
        "Data Source=trading-db.ahml1.ru;" & _
        "Initial Catalog=ALM_TEST;" & _
        "Integrated Security=SSPI;"

    conn.Open
    conn.CommandTimeout = 120

    '========================
    ' Проверка миграции таблицы
    '========================

    stage = "Проверка наличия IS_FLOATRATE в SQL"

    conn.Execute _
        "IF COL_LENGTH(N'alm_history.liquidity_rates_v2'," & _
        "N'IS_FLOATRATE') IS NULL " & _
        "THROW 50020,N'Сначала выполните миграцию liquidity_rates_v2.',1;", _
        , 128

    '========================
    ' Формирование SQL
    '========================

    stage = "Формирование SQL"

    joinKey = "t.term=s.term " & _
              "AND t.IS_PDR=s.IS_PDR " & _
              "AND t.IS_FINANCE_LCR=s.IS_FINANCE_LCR " & _
              "AND t.IS_FLOATRATE=s.IS_FLOATRATE "

    sql = "SET NOCOUNT ON; SET XACT_ABORT ON; "
    sql = sql & "SET ANSI_NULLS ON; "
    sql = sql & "SET ANSI_PADDING ON; "
    sql = sql & "SET ANSI_WARNINGS ON; "
    sql = sql & "SET ARITHABORT ON; "
    sql = sql & "SET QUOTED_IDENTIFIER ON; "
    sql = sql & "SET CONCAT_NULL_YIELDS_NULL ON; "
    sql = sql & "SET NUMERIC_ROUNDABORT OFF; "
    sql = sql & "SET IMPLICIT_TRANSACTIONS OFF; "

    sql = sql & "SET TRANSACTION ISOLATION LEVEL SERIALIZABLE; "
    sql = sql & "BEGIN TRY BEGIN TRAN; "

    sql = sql & "DECLARE @dt DATE=CONVERT(DATE,'" & dtFrom & "',112); "
    sql = sql & "DECLARE @cur CHAR(3)='" & curCode & "'; "
    sql = sql & "DECLARE @openEnd DATE=CONVERT(DATE,'44440101',112); "

    sql = sql & "IF @dt>@openEnd "
    sql = sql & "THROW 50021,N'Некорректная дата загрузки.',1; "

    '========================
    ' Исходные данные Excel
    '========================

    sql = sql & "DECLARE @src TABLE ("
    sql = sql & "term INT NOT NULL,"
    sql = sql & "IS_PDR INT NOT NULL,"
    sql = sql & "IS_FINANCE_LCR INT NOT NULL,"
    sql = sql & "IS_FLOATRATE INT NOT NULL,"
    sql = sql & "value FLOAT NOT NULL,"
    sql = sql & "PRIMARY KEY(term,IS_PDR,IS_FINANCE_LCR,IS_FLOATRATE)); "

    sql = sql & "INSERT INTO @src "
    sql = sql & "(term,IS_PDR,IS_FINANCE_LCR,IS_FLOATRATE,value) "
    sql = sql & "VALUES " & valuesSQL & "; "

    '========================
    ' Проверка пересечений
    '========================

    sql = sql & "IF EXISTS (SELECT 1 "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur "
    sql = sql & "AND @dt BETWEEN t.dt_from AND t.dt_to "
    sql = sql & "GROUP BY t.term,t.IS_PDR,"
    sql = sql & "t.IS_FINANCE_LCR,t.IS_FLOATRATE "
    sql = sql & "HAVING COUNT_BIG(*)>1) "
    sql = sql & "THROW 50022,N'Обнаружены пересекающиеся интервалы.',1; "

    '========================
    ' Определение новых записей
    '========================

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
    sql = sql & "SELECT 1 "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "WHERE " & joinKey
    sql = sql & "AND t.cur=@cur AND t.dt_from=@dt); "

    '========================
    ' Обновление существующей даты
    '========================

    sql = sql & "UPDATE t SET "
    sql = sql & "value=s.value,load_dt=GETDATE() "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur AND t.dt_from=@dt; "

    '========================
    ' Закрытие предыдущих периодов
    '========================

    sql = sql & "UPDATE t SET dt_to=DATEADD(DAY,-1,@dt) "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @new s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur "
    sql = sql & "AND t.dt_from<@dt AND t.dt_to>=@dt; "

    '========================
    ' Вставка новых записей
    '========================

    sql = sql & "INSERT INTO alm_history.liquidity_rates_v2 ("
    sql = sql & "dt_from,dt_to,term,cur,IS_PDR,"
    sql = sql & "IS_FINANCE_LCR,IS_FLOATRATE,value,load_dt) "

    sql = sql & "SELECT @dt,s.dt_to,s.term,@cur,s.IS_PDR,"
    sql = sql & "s.IS_FINANCE_LCR,s.IS_FLOATRATE,s.value,GETDATE() "
    sql = sql & "FROM @new s; "

    '========================
    ' Проверка результата
    '========================

    sql = sql & "IF (SELECT COUNT_BIG(*) "
    sql = sql & "FROM alm_history.liquidity_rates_v2 t "
    sql = sql & "JOIN @src s ON " & joinKey
    sql = sql & "WHERE t.cur=@cur AND t.dt_from=@dt "
    sql = sql & "AND t.dt_to>=@dt AND t.value=s.value) "
    sql = sql & "<>(SELECT COUNT_BIG(*) FROM @src) "
    sql = sql & "THROW 50023,N'Не совпадает количество или значение ставок.',1; "

    sql = sql & "IF EXISTS (SELECT 1 "
    sql = sql & "FROM @src s "
    sql = sql & "LEFT JOIN alm_history.liquidity_rates_v2 t "
    sql = sql & "ON " & joinKey
    sql = sql & "AND t.cur=@cur "
    sql = sql & "AND @dt BETWEEN t.dt_from AND t.dt_to "
    sql = sql & "GROUP BY s.term,s.IS_PDR,"
    sql = sql & "s.IS_FINANCE_LCR,s.IS_FLOATRATE "
    sql = sql & "HAVING COUNT(t.id)<>1) "
    sql = sql & "THROW 50024,N'Нарушена уникальность действующих ставок.',1; "

    '========================
    ' Завершение транзакции
    '========================

    sql = sql & "COMMIT TRAN; END TRY "
    sql = sql & "BEGIN CATCH "
    sql = sql & "IF XACT_STATE()<>0 ROLLBACK TRAN; "
    sql = sql & "THROW; END CATCH;"

    '========================
    ' Выполнение SQL
    '========================

    stage = "Загрузка в liquidity_rates_v2"

    conn.Execute sql, , 128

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
               vbCrLf & "Валюта: " & curCode & _
               vbCrLf & "Обработано записей: " & recordCount & _
               vbCrLf & "FIX: 56" & _
               vbCrLf & "FLOAT: 56", vbInformation

    End If

End Sub


Private Function LiqUL_ReadInt( _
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

    LiqUL_ReadInt = CLng(d)

    Exit Function

BadValue:

    Err.Raise vbObjectError + 1010, , _
        "Некорректное целое значение в " & cell.Address

End Function


Private Function LiqUL_ReadRate( _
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

    LiqUL_ReadRate = _
        Application.WorksheetFunction.NumberValue(s, ".", " ") / 100#

    Exit Function

BadRate:

    On Error GoTo 0

    Err.Raise vbObjectError + 1011, , _
        "Некорректная ставка в " & cell.Address & _
        ". Ожидается значение в процентах."

End Function


Private Function LiqUL_FindSheet( _
    ByVal wb As Workbook, _
    ByVal sheetName As String) As Worksheet

    Dim ws As Worksheet
    Dim matched As Worksheet
    Dim matches As Long
    Dim sheetList As String

    For Each ws In wb.Worksheets

        If StrComp(ws.Name, sheetName, vbTextCompare) = 0 Then

            Set LiqUL_FindSheet = ws
            Exit Function

        End If

        If LiqUL_NormalizeName(ws.Name) = _
           LiqUL_NormalizeName(sheetName) Then

            matches = matches + 1
            Set matched = ws

        End If

        sheetList = sheetList & vbCrLf & ws.Name

    Next ws

    If matches = 1 Then

        Set LiqUL_FindSheet = matched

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


Private Function LiqUL_NormalizeName( _
    ByVal s As String) As String

    s = LCase$(s)
    s = Replace(s, " ", "")
    s = Replace(s, ChrW(160), "")
    s = Replace(s, ChrW(8239), "")
    s = Replace(s, vbTab, "")

    LiqUL_NormalizeName = s

End Function
