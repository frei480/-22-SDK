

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary - свойства ](ikompaslibrary_props.md) IsOnApplication7 - Получить тип версии API, используемого библиотекой | Scroll [ [ [ ](ikompaslibrary_libraryhelpfile.md "К следующему разделу")](ikompaslibrary_props.md "На уровень выше")](ikompaslibrary_isfunctionenable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Тип данных: BOOL

Синтаксис:

HRESULT IsOnApplication7( VARIANT_BOOL * Result );

Примечание:

Если библиотека поддерживает данный метод и возвращает TRUE, в функцию [IKompasLibrary::InitLibrary](ikompaslibrary_initlibrary.md) передается интерфейс [IApplication](iapplication.md) иначе будет передаваться интерфейс [KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |