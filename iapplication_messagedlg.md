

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - методы ](iapplication_methods.md) MessageDlg - Выдать модельное сообщение | Scroll [ [ [ ](iapplication_quit.md "К следующему разделу")](iapplication_methods.md "На уровень выше")](iapplication_messageboxex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Синтаксис Automation:

long MessageDlg( OLE_HANDLE Parent, BSTR Text, BSTR Caption, BSTR Explanation, long Flags, BSTR PositiveButton, BSTR NegativeButton, BSTR CancelButton, long HelpId, BSTR HelpFileName );

Синтаксис COM:

HRESULT MessageDlg( OLE_HANDLE Parent, BSTR Text, BSTR Caption, BSTR Explanation, long Flags, BSTR PositiveButton, BSTR NegativeButton, BSTR CancelButton, long HelpId, BSTR HelpFileName, long * Result );

Возвращаемое значение:

|  | \- идентификатор нажатой в диалоге кнопки. |
| --- | --- |
  
Входные параметры:

| Parent | \- дескриптор родительского окна, |
| --- | --- |
| Text | \- текст сообщения, |
| Caption | \- заголовок, |
| Explanation | \- дополнительный текст сообщения, |
| Flags | \- флаги, |
| PositiveButton | \- текст кнопки для позитивного результата, |
| NegativeButton | \- текст кнопки для негативного результата, |
| CancelButton | \- текст кнопки для отмены, |
| HelpId | \- идентификатор справки, |
| HelpFileName | \- имя файла справки. |
  
Примечание:

1\. Параметр Flags и возвращаемое значение соответствует аналогичной функции WinApi MessageBox.

2\. Тексты кнопок не обязательные параметры.

3\. Если тексты не заданы, используются названия кнопок по умолчанию.

4\. Наличие кнопок в диалоге зависит от параметра Flags.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |