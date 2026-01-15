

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ILibraryManager ](ilibrarymanager.md) > [ILibraryManager- методы ](ilibrarymanager_methods.md) SetCurrentLibrary - Установить текущую прикладную библиотеку | Scroll [ [ [ ](ilibrary.md "К следующему разделу")](ilibrarymanager_methods.md "На уровень выше")](ilibrarymanager_removefolder.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilibrarymanager.md)

Синтаксис Automation:

BOOL SetCurrentLibrary (LPDISPATCH pVal);

Синтаксис COM:

HRESULT SetCurrentLibrary ([in] IProceduresLibrary* pVal, [out, retval] VARIANT_BOOL* result);

Входные параметры:

| pVal | \- интерфейс библиотеки [IProceduresLibrary](iprocedureslibrary.md), которую нужно сделать текущей. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- библиотека стала текущей, |
| --- | --- |
| FALSE | \- в случае ошибки. |
  
Примечание:

Данный метод следует использовать осторожно, иначе можно нарушить последовательность выполнения библиотек.

Метод может быть применен к подключенной библиотеке.

Метод позволяет остановить режим [SystemControlStart](kompasobject_kssystemcontrolstart.md), запущенный не из выполняемой (текущей) библиотеки. Для этого необходимо выполнить следующие действия:

1\. При помощи свойства [SystemControlStartLibrary](ilibrarymanager_systemcontrolstartlibrary.md) получить библиотеку, вызвавшую SystemControlStart.

2\. Сделать ее текущей методом SetCurrentLibrary.

3\. При помощи метода [ksSystemControlStop](kompasobject_kssystemcontrolstop.md) вернуть управление библиотеке, которая запустила SystemControlStart.

4\. Восстановить в качестве текущей выполняемую ранее библиотеку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |