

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс ksKompasLibrary ](kskompaslibrary.md) > [ksKompasLibrary - методы ](kskompaslibrary_methods.md) IsOnApplication7 - Получить тип версии API, используемого библиотекой | Scroll [ [ [ ](kskompaslibrary_libinterfacenotifyentry.md "К следующему разделу")](kskompaslibrary_methods.md "На уровень выше")](kskompaslibrary_externalruncommand.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompaslibrary.md)

Синтаксис:

VARIANT_BOOL IsOnApplication7();

Примечание:

Если библиотека поддерживает данный метод и возвращает TRUE, в функцию [ksKompasLibrary::ExternalRunCommand](kskompaslibrary_externalruncommand.md) и [ksKompasLibrary::LibInterfaceNotifyEntry](kskompaslibrary_libinterfacenotifyentry.md) передается интерфейс [IApplication](iapplication.md) иначе передается интерфейс [KompasObject.](kompasobject.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |