SELECT COUNT(DISTINCT v.CLI_ID) AS unique_clients
FROM ALM.ALM.vw_balance_rest_all v
WHERE v.DT_REP = '20261223'
  AND v.DT_CLOSE >= '20261225'
  AND v.DT_CLOSE <  '20270111'
  AND v.section_name = N'Срочные'
  AND v.block_name = N'Привлечение ФЛ'
  AND v.ap = N'Пассив'
  AND v.od_flag = 1
  AND v.cur = '810'
  AND v.OUT_RUB > 0
  AND v.termdays BETWEEN 28 AND 1830

  AND (
      v.TSegmentName = N'ДЧБО'
      OR v.PROD_NAME_res IN (
          N'Классический',
          N'Привилегия',
          N'Достояние',
          N'Достояние без опций',
          N'Достояние с пополнением и снятием',
          N'Достояние (перем.ст.) без опций',
          N'Достояние (перем.ст.) с пополнением и снятием'
      )
  )

  AND (
      v.PROD_NAME_res IS NULL
      OR v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS NOT IN (
          N'ДОМа надёжно', N'Всё в ДОМ',
          N'Надёжный', N'Надёжный VIP',
          N'Надёжный премиум', N'Надёжныйпромо',
          N'Надёжный промо', N'Надёжный старт',
          N'Надёжный T2', N'Надёжный Т2',
          N'Надёжный Мегафон', N'Надёжныйпрайм',
          N'Надёжный прайм', N'Надёжный процент',
          N'Надёжныйпроцент', N'Могучий'
      )
  );
