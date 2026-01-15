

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс IInsertsLibraries ](iinsertslibraries.md) > [IInsertsLibraries - методы ](iinsertslibraries_methods.md) Add - Добавить элемент в коллекцию | Scroll [ [ [ ](iprocedures.md "К следующему разделу")](iinsertslibraries_methods.md "На уровень выше")](iinsertslibraries_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertslibraries.md)

Синтаксис Automation:

LPDISPATCH Add( LPCTSTR PathName, LPCTSTR LibManagerFolder );

Синтаксис COM:

HRESULT Add( BSTR PathName, BSTR LibManagerFolder, IInsertsLibrary** Result);

Входные параметры:

| PathName | \- путь к библиотеке документов, |
| --- | --- |
| LibManagerFolder | \- раздел в менеджере библиотек. |
  
Возвращаемое значение:

|  | \- указатель на интерфейс библиотеки документов [IInsertsLibrary](iinsertslibrary.md), библиотека регистрируется в менеджере библиотек (В V17 Конфигуратор). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |