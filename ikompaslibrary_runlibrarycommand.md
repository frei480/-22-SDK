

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary- методы ](ikompaslibrary_methods.md) RunLibraryCommand - Выполнить команду библиотеки | Scroll [ [ [ ](ikompaslibrarymenu.md "К следующему разделу")](ikompaslibrary_methods.md "На уровень выше")](ikompaslibrary_getlibrarycommandstate.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Синтаксис:

HRESULT RunLibraryCommand( long Command, long DemoMode, long * Result );

Входные параметры:

| Command | \- номер команды приложения, |
| --- | --- |
| DemoMode | \- признак деморежима: \- 0 - обычный режим, \- 1 - вызов из дистрибутивной задачи в деморежиме, \- 2 - вызов из демоверсии. |
  
Возвращаемое значение:

Не используется

Примечание:

При вызове команды библиотеки из меню панели инструментов или при редактировании библиотечного элемента по двойному нажатию кнопки мыши управление передается этому методу с номером выбранной команды.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |