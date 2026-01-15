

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibrary ](ilibrary.md) > [ILibrary - методы ](ilibrary_methods.md) > [Интерфейс IProceduresLibrary ](iprocedureslibrary.md) > [IProceduresLibrary - методы ](iprocedureslibrary_methods.md) SystemControlStart - Передать управление системе из под библиотеки | Scroll [ [ [ ](iprocedureslibrary_systemcontrolstop.md "К следующему разделу")](iprocedureslibrary_methods.md "На уровень выше")](iprocedureslibrary_openhelp.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocedureslibrary.md)

Синтаксис Automation:

ksSystemControlStartEnum SystemControlStart( BSTR menuCommand );

Синтаксис COM:

HRESULT SystemControlStart([in] BSTR menuCommand, [out, retval] ksSystemControlStartEnum* pVal);

Входные параметры:

| PathFolder | \- путь к папке, |
| --- | --- |
| post | \- TRUE - отложенное выполнение. |
  
Возвращаемое значение:

| [ksSystemControlStartEnum](kssystemcontrolstartenum.md) |  |
| --- | --- |
  
Примечание:

Библиотечная функция отдает управление КОМПАС-ГРАФИК для интерактивной доработки документа. Возврат в библиотечную функцию будет осуществлен после нажатия команды в меню Библиотеки, обозначенной строкой menuCommand.

Если строка не задана, то ей автоматически будет присвоено значение "Вернуться в библиотеку" (функция вернет ksSCStoppedByMenuCommand). Или при вызове из этой же библиотеки [SystemControlStop](iprocedureslibrary_systemcontrolstop.md) (функция вернет ksSCStopItself). Библиотека, находясь в этом режиме, как бы замирает на вызове SystemControlStart. Если этот режим вызван в другой библиотеке, то в данной библиотеке режим выполняться не будет (функция вернет ksSCStartedByAnotherLibrary). Только одна библиотека может находиться в режиме SystemControlStart.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |