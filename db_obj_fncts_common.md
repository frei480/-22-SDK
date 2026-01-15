

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) Функции работы с базами данных | Scroll [ [ [ ](closetextfile.md "К следующему разделу")](cn1731963.md "На уровень выше")](systemcontrolstop.md "К предыдущему разделу") |
| --- | --- |
  
Функции работы с базами данных обеспечивают работу с базами данных, доступ к которым осуществляется через интерфейс ODBCODBC, и базами данных, сохраненными в формате текстового файла loa.

Работа с базой данных начинается с создания ее блока заголовка функцией [CreateDB](createdb.md). Блок заголовка базы данных является управляющей структурой, содержащей имя базы данных и ее параметры. Конкретная привязка блока заголовка к файлу базы данных осуществляется функцией [ConnectDB](connectdb.md), причем в процессе работы возможно его отсоединение и повторное связывание.

Перед выполнением запроса необходимо создать специальный буфер, называемый отношением. Структура задается блоком функций [Relation](relation.md).....[EndRelation](endrelation.md), внутри которого определяются перечень полей и их типы. Сам запрос задается функцией [DoStatement](dostatement.md), а его условие можно определить с помощью функции [Condition](condition.md) или [ConditionW](conditionw.md) (Unicode). После выполнения запроса можно последовательно получить с помощью функции [ReadRecord](readrecord.md) все записи базы данных, соответствующие условию запроса.

Подразделы:

[CloseTextFile - Закрыть текстовый файл запросов ](closetextfile.md)

[Condition - Задать новое условие запроса ](condition.md)

[ConditionW - Задать новое условие запроса (Unicode) ](conditionw.md)

[ConnectDB - Связать заголовок и базу данных ](connectdb.md)

[ConnectDBW - Связать заголовок и базу данных (Unicode) ](connectdbw.md)

[CreateDB - Создать блок заголовка базы данных ](createdb.md)

[CreateDBW - Создать блок заголовка базы данных (Unicode) ](createdbw.md)

[DeleteDB - Удалить блок заголовка базы данных ](deletedb.md)

[DisconnectDB - Отсоединить блок заголовка от базы данных ](disconnectdb.md)

[DoStatement - Выполнить запрос базы данных ](dostatement.md)

[DoStatementW - Выполнить запрос базы данных (Unicode) ](dostatementw.md)

[EndRelation - Завершить описание отношения ](endrelation.md)

[FreeStatement - Освободить запрос базы данных ](freestatement.md)

[GetColumnName - Считать имя колонки таблицы из базы данных ](getcolumnname.md)

[GetColumnNameW - Считать имя колонки таблицы из базы данных (Unicode) ](getcolumnnamew.md)

[GetTableName - Считать имя таблицы из базы данных ](gettablename.md)

[GetTableNameW - Считать имя таблицы из базы данных (Unicode) ](gettablenamew.md)

[IsODBCOkey - Проверить подключение ODBC ](isodbcokey.md)

[ksOpenTextFileEx - Открыть текстовый файл, в котором хранятся SQL запросы ](ksopentextfileex.md)

[ksOpenTextFileExW - Открыть текстовый файл, в котором хранятся SQL запросы (Unicode) ](ksopentextfileexw.md)

[OpenTextFile - Открыть текстовый файл запросов ](opentextfile.md)

[OpenTextFileW - Открыть текстовый файл запросов (Unicode) ](opentextfilew.md)

[RChar - Определить строковое поле в отношении ](rchar.md)

[RCharW - Определить строковое поле wchar_t[size] в отношении (Unicode) ](rcharw.md)

[RDouble - Определить double-поле в отношении ](rdouble.md)

[RDoubleW - Определить double-поле в отношении (Unicode) ](rdoublew.md)

[Relation - Создать новое отношение ](relation.md)

[RFloat - Определить в отношении поле типа float ](rfloat.md)

[RFloatW - Определить в отношении поле типа float (Unicode) ](rfloatw.md)

[RInt - Определить в отношении поле типа short int ](rint.md)

[RIntW - Определить в отношении поле типа short int (Unicode) ](rintw.md)

[RLong - Определить в отношении поле типа int или long int ](rlong.md)

[RLongW - Определить в отношении поле типа int или long int (Unicode) ](rlongw.md)

[ReadRecord - Получить запись базы данных ](readrecord.md)

[ReadStrFromTextFile - Считать строку из текстового файла запросов ](readstrfromtextfile.md)

[ReadStrFromTextFileW - Считать строку из текстового файла запросов (Unicode) ](readstrfromtextfilew.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |