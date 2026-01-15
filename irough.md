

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) Интерфейс IRough | Scroll [ [ [ ](irough_props.md "К следующему разделу")](bb3219840.md "На уровень выше")](idrawingtext_y.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс обозначения шероховатости.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IDrawingObject](idrawingobject.md)

[IRough](irough.md)

[IRoughParams](iroughparams.md)

Описание:

Интерфейс позволяет получить и задать свойства обозначения шероховатости.

Интерфейс можно получить у коллекции обозначений шероховатости, используя свойство [IRoughs::Rough](iroughs_rough.md) или метод [IRoughs::Add](iroughs_add.md).

После задания параметров размера требуется вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Интерфейс [IRoughParams](iroughparams.md) является дополнительным. Его можно получить с помощью метода [IUnknown::QueryInterface](recomendation.md).

Подразделы:

[IRough - свойства ](irough_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |