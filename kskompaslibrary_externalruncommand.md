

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс ksKompasLibrary ](kskompaslibrary.md) > [ksKompasLibrary - методы ](kskompaslibrary_methods.md) ExternalRunCommand - Выполнить команду библиотеки | Scroll [ [ [ ](kskompaslibrary_isonapplication7.md "К следующему разделу")](kskompaslibrary_methods.md "На уровень выше")](kskompaslibrary_externalmenuitem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompaslibrary.md)

Синтаксис:

void ExternalRunCommand([in]short command, [in]short mode, LPDISPATCH ApplicationInterface );

Входные параметры:

| command | \- номер команды приложения, |
| --- | --- |
| mode- | \- признак деморежима: \- 0 - обычный режим, \- 1 - вызов из дистрибутивной задачи в деморежиме, – 2 - вызов из демоверсии; |
| ApplicationInterface | \- Указатель на интерфейс приложения Компас 3D. |
  
Примечание:

Параметр ApplicationInterface может быть указателем на интерфейс [IApplication](iapplication.md), если реализован метод [ksKompasLibrary::IsOnApplication7](kskompaslibrary_isonapplication7.md), и этот метод вернул значение TRUE, т.е. библиотека работает на API версии 7. Во всех остальных случаях параметр ApplicationInterface будет указателем на интерфейс [KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |