USE [ALM_TEST];
GO

CREATE TABLE [alm_history].[float_rates_fl_pricing] (
    [id] INT IDENTITY(1,1) PRIMARY KEY,
    [dt_from] DATE NOT NULL,
    [dt_to] DATE NOT NULL DEFAULT ('4444-01-01'),
    [term] INT NOT NULL,
    [cur] CHAR(3) NOT NULL,
    [rate_type] NVARCHAR(50) NOT NULL,
    [value] FLOAT NOT NULL,
    [load_dt] DATETIME NOT NULL DEFAULT (GETDATE()),

    CONSTRAINT UQ_float_rates_fl_pricing
        UNIQUE (cur, term, rate_type, dt_from)
);
GO



Option Explicit

Sub ImportFloatRatesToDB_rub()

    Dim ws As Worksheet, conn As Object
    Dim lastCol As Long, col As Long, r As Long
    Dim termDay As Long, rateValue As Double
    Dim currencyCode As String, startDate As String
    Dim rateTypes As Variant, v As Variant
    Dim sql As String, valuesSQL As String
    Dim errText As String, recordCount As Long

    On Error GoTo ErrorHandler

    Set ws = ThisWorkbook.Worksheets("Надбавки ФЛ float rub")

    currencyCode = UCase$(Trim$(ws.Range("B1").Value))

    If currencyCode <> "RUR" Then
        Err.Raise vbObjectError + 1, , "В B1 ожидается RUR"
    End If

    If Not IsDate(ws.Range("B2").Value) Then
        Err.Raise vbObjectError + 2, , "Некорректная дата в B2"
    End If

    startDate = Format$(ws.Range("B2").Value, "yyyymmdd")
    lastCol = ws.Cells(5, ws.Columns.Count).End(xlToLeft).Column

    rateTypes = Array("nadbavka", _
                      "Пополнение депозита", _
                      "Снятие депозита")

    For col = 2 To lastCol

        v = ws.Cells(5, col).Value2

        If Not IsNumeric(v) Then
            Err.Raise vbObjectError + 3, , _
                "Некорректный срок: " & ws.Cells(5, col).Address
        End If

        If CDbl(v) <= 0 Or CDbl(v) <> Fix(CDbl(v)) Then
            Err.Raise vbObjectError + 4, , "Некорректный срок"
        End If

        termDay = CLng(v)

        For r = 6 To 8

            v = ws.Cells(r, col).Value2

            If IsError(v) Then
                Err.Raise vbObjectError + 5, , _
                    "Ошибка в ячейке " & ws.Cells(r, col).Address
            End If

            If Len(Trim$(CStr(v))) > 0 Then

                rateValue = ParseFloatRate(v)

                If Len(valuesSQL) > 0 Then valuesSQL = valuesSQL & ","

                valuesSQL = valuesSQL & "(" & termDay & ",N'" & _
                    rateTypes(r - 6) & "'," & _
                    Trim$(Str$(rateValue)) & ")"

                recordCount = recordCount + 1

            End If

        Next r

    Next col

    If recordCount = 0 Then
        Err.Raise vbObjectError + 6, , "Нет данных для загрузки"
    End If

    Set conn = CreateObject("ADODB.Connection")

    conn.ConnectionString = _
        "Provider=SQLOLEDB;" & _
        "Data Source=trading-db.ahml1.ru;" & _
        "Initial Catalog=ALM_TEST;" & _
        "Integrated Security=SSPI;"

    conn.Open

    sql = "SET NOCOUNT ON; SET XACT_ABORT ON; "
    sql = sql & "SET TRANSACTION ISOLATION LEVEL SERIALIZABLE; "
    sql = sql & "BEGIN TRY BEGIN TRAN; "

    sql = sql & "DECLARE @dt DATE = CONVERT(DATE,'" & startDate & "',112); "
    sql = sql & "DECLARE @cur CHAR(3) = '" & currencyCode & "'; "

    sql = sql & "DECLARE @src TABLE ("
    sql = sql & "term INT, rate_type NVARCHAR(50), value FLOAT,"
    sql = sql & "PRIMARY KEY(term,rate_type)); "

    sql = sql & "INSERT INTO @src VALUES " & valuesSQL & "; "

    sql = sql & "UPDATE t SET value = s.value, load_dt = GETDATE() "
    sql = sql & "FROM alm_history.float_rates_fl_pricing t "
    sql = sql & "JOIN @src s ON t.term = s.term "
    sql = sql & "AND t.rate_type = s.rate_type "
    sql = sql & "WHERE t.cur = @cur AND t.dt_from = @dt; "

    sql = sql & "INSERT INTO alm_history.float_rates_fl_pricing "
    sql = sql & "(dt_from,term,cur,rate_type,value) "
    sql = sql & "SELECT @dt,s.term,@cur,s.rate_type,s.value "
    sql = sql & "FROM @src s WHERE NOT EXISTS ("
    sql = sql & "SELECT 1 FROM alm_history.float_rates_fl_pricing t "
    sql = sql & "WHERE t.dt_from = @dt AND t.cur = @cur "
    sql = sql & "AND t.term = s.term AND t.rate_type = s.rate_type); "

    sql = sql & ";WITH periods AS ("
    sql = sql & "SELECT t.id, ISNULL(DATEADD(DAY,-1,"
    sql = sql & "LEAD(t.dt_from) OVER ("
    sql = sql & "PARTITION BY t.cur,t.term,t.rate_type "
    sql = sql & "ORDER BY t.dt_from)),"
    sql = sql & "CONVERT(DATE,'44440101',112)) AS new_dt_to "
    sql = sql & "FROM alm_history.float_rates_fl_pricing t "
    sql = sql & "JOIN @src s ON t.term = s.term "
    sql = sql & "AND t.rate_type = s.rate_type "
    sql = sql & "WHERE t.cur = @cur) "

    sql = sql & "UPDATE t SET dt_to = p.new_dt_to "
    sql = sql & "FROM alm_history.float_rates_fl_pricing t "
    sql = sql & "JOIN periods p ON t.id = p.id "
    sql = sql & "WHERE t.dt_to <> p.new_dt_to; "

    sql = sql & "COMMIT TRAN; END TRY "
    sql = sql & "BEGIN CATCH "
    sql = sql & "IF @@TRANCOUNT > 0 ROLLBACK TRAN; "
    sql = sql & "THROW; END CATCH;"

    conn.Execute sql
    conn.Close

    MsgBox "Данные успешно загружены. Записей: " & _
           recordCount, vbInformation

    Exit Sub

ErrorHandler:

    errText = Err.Description

    On Error Resume Next

    If Not conn Is Nothing Then
        If conn.State = 1 Then conn.Close
    End If

    MsgBox "Ошибка: " & errText, vbCritical

End Sub


Private Function ParseFloatRate(ByVal v As Variant) As Double

    Dim s As String

    If VarType(v) = vbString Then

        s = Trim$(CStr(v))

        If Right$(s, 1) <> "%" Then
            Err.Raise vbObjectError + 7, , _
                "Некорректная ставка: " & s
        End If

        s = Replace(Left$(s, Len(s) - 1), ",", ".")

        ParseFloatRate = _
            Application.WorksheetFunction.NumberValue(s, ".", " ") / 100

    ElseIf IsNumeric(v) Then

        ParseFloatRate = CDbl(v)

    Else

        Err.Raise vbObjectError + 8, , "Некорректная ставка"

    End If

End Function
