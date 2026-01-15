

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Интерфейс IApplication ](iapplication.md) > [IApplication - методы ](iapplication_methods.md) MessageBoxEx - Выдать всплывающее сообщение | Scroll [ [ [ ](iapplication_messagedlg.md "К следующему разделу")](iapplication_methods.md "На уровень выше")](iapplication_iskompascommandcheck.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplication.md)

Синтаксис Automation:

long MessageBoxEx( BSTR Text, BSTR Caption, long Flags )

Синтаксис COM:

HRESULT MessageBoxEx( BSTR Text, BSTR Caption, long Flags, long * Result );

Входные параметры:

| Text | \- текст сообщения, |
| --- | --- |
| Caption | \- заголовок сообщения, |
| Flags | \- флаги. |
  
Примечание:

Параметр Flags и возвращаемое значение соответствует аналогичной функции WinApi MessageBox.

Дополнительно функция позволяет выдать всплывающее сообщение если в настройках Компас установлен признак Сервис->Параметры->Система->Общее->Всплывающие сообщения->Использовать всплывающие сообщения вместо информационных диалогов.

Сообщение выдается всплывающим, если используется комбинация флагов MB_OK | MB_ICONINFORMATION или MB_OK | MB_ICONWARNING.

Если установлены какие-либо другие флаги, то сообщение выдается как обычное сообщение типа MessageBox.

Если не задан заголовок сообщения, выдается умолчательный заголовок - «Сообщение библиотеки».

Если не задан текст сообщения, выдается сообщение о текущей ошибке аналогично функции [MessageBoxResult](messageboxresult.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |