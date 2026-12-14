Option Explicit

Sub sendControlling()

    Dim reportSheet As Worksheet
    Dim optSheet As Worksheet
    Dim liqUlSheet As Worksheet
    Dim floatSheet As Worksheet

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

    On Error GoTo ErrorHandler

    Application.ScreenUpdating = False

    Set reportSheet = Worksheets("Шаблон")

    t = Format(reportSheet.Range("B2").Value, "DD.MM.YYYY")

    '========================
    ' Флаги
    '========================

    With Worksheets("Формат для отправок")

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
    ' Листы
    '========================

    If sendOptions Then
        Set optSheet = Worksheets("Опции вклады ФЛ в любойвалюте")
    End If

    If sendLiqUL Then
        Set liqUlSheet = Worksheets("Ставка ликвидностидепозиты ЮЛ")
    End If

    If sendFloat Then
        Set floatSheet = Worksheets("Надбавки ФЛ float rub")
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
    ' 1. RUB
    '========================

    If sendMain Then

        AppendControllingBlock sel, _
            reportSheet.Range("AP43:AY44"), _
            "установить следующие доплаты за ликвидность " & _
            "по безопциональным вкладам ФЛ в рублях " & _
            "с фиксированной ставкой (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 2. CNY
    '========================

    If sendCNY Then

        AppendControllingBlock sel, _
            reportSheet.Range("BB43:BK44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в юанях (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 3. USD
    '========================

    If sendUSD Then

        AppendControllingBlock sel, _
            reportSheet.Range("BM43:BV44"), _
            "установить следующие доплаты за ликвидность " & _
            "по всем вкладам ФЛ в долларах США (см. таблицу ниже):", _
            firstBlock

    End If

    '========================
    ' 4. Опции ФЛ FIX
    '========================

    If sendOptions Then

        optCur = Trim(CStr(optSheet.Range("B1").Value))

        If optCur <> "" Then

            optText = "установить платы за опции по вкладам ФЛ " & _
                      "с фиксированной ставкой в валюте " & _
                      optCur & " (см. таблицу ниже):"

        Else

            optText = "установить платы за опции по вкладам ФЛ " & _
                      "(см. таблицу ниже):"

        End If

        AppendControllingBlock sel, _
            optSheet.Range("A5:J7"), _
            optText, _
            firstBlock

    End If

    '========================
    ' 5. Компоненты ФЛ FLOAT
    '========================

    If sendFloat Then

        AppendControllingBlock sel, _
            floatSheet.Range("A5:K8"), _
            "изменить компоненты трансфертного ценообразования " & _
            "вкладов ФЛ с плавающей ставкой (см. таблицу ниже):", _
            firstBlock, True

    End If

    '========================
    ' 6. Ликвидность ЮЛ
    '========================

    If sendLiqUL Then

        liqDate = Trim(CStr(liqUlSheet.Range("B2").Value))

        AppendControllingBlock sel, _
            liqUlSheet.Range("A5:Q9"), _
            "установить платы за ликвидность депозитов ЮЛ/ФО " & _
            "(действующие как для фикс. так и для float значений) " & _
            "в зависимости от права досрочного расторжения/НСО, " & _
            "которые начнут действовать с " & liqDate & _
            " (см. таблицу ниже):", _
            firstBlock

    End If

Cleanup:

    Application.ScreenUpdating = True

    Set reportSheet = Nothing
    Set optSheet = Nothing
    Set liqUlSheet = Nothing
    Set floatSheet = Nothing
    Set OutApp = Nothing
    Set OutMail = Nothing
    Set wEditor = Nothing
    Set sel = Nothing

    Exit Sub

ErrorHandler:

    MsgBox "Ошибка №" & Err.Number & ": " & Err.Description, vbCritical

    GoTo Cleanup

End Sub


Private Sub AppendControllingBlock( _
    ByVal sel As Object, _
    ByVal tableRange As Range, _
    ByVal blockText As String, _
    ByRef firstBlock As Boolean, _
    Optional ByVal usePlural As Boolean = False)

    Dim prefix As String

    If usePlural Then

        If firstBlock Then
            prefix = "Просим вас "
        Else
            prefix = "Также просим вас "
        End If

    Else

        If firstBlock Then
            prefix = "Прошу "
        Else
            prefix = "Также прошу "
        End If

    End If

    sel.TypeText prefix & blockText
    sel.TypeParagraph

    tableRange.Worksheet.Activate
    tableRange.Copy

    sel.Paste
    sel.Collapse 0
    sel.TypeParagraph
    sel.TypeParagraph

    firstBlock = False

End Sub
