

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary- методы ](ikompaslibrary_methods.md) InitLibrary - Инициализация библиотеки, подписка на события | Scroll [ [ [ ](ikompaslibrary_fillcontextpanel.md "К следующему разделу")](ikompaslibrary_methods.md "На уровень выше")](ikompaslibrary_createmacrofromsample.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Синтаксис:

HRESULT InitLibrary( LPDISPATCH ApplicationInterface, VARIANT_BOOL * Result );

Входные параметры:

| ApplicationInterface | \- интерфейс приложения Компас 3D. |
| --- | --- |
  
Возвращаемое значение:

Не используется.

Примечание:

Параметр ApplicationInterface может быть указателем на интерфейс [IApplication](iapplication.md), если приложение поддерживает метод [IKompasLibrary::IsOnApplication7](ikompaslibrary_isonapplication7.md), и этот метод вернул значение TRUE, т.е. библиотека работает на API версии 7. Во всех остальных случаях параметр ApplicationInterface будет указателем на интерфейс [KompasObject](kompasobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |