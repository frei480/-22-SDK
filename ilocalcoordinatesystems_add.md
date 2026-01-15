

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCoordinateSystems ](ilocalcoordinatesystems.md) > [ILocalCoordinateSystems - методы ](ilocalcoordinatesystems_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](ilocalcoordinatesystems_setcurrent.md "К следующему разделу")](ilocalcoordinatesystems_methods.md "На уровень выше")](ilocalcoordinatesystems_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystems.md)

Синтаксис Automation:

LPDISPATCH Add();

Синтаксис COM:

HRESULT Add( ILocalCoordinateSystem** Result);

Возвращаемое значение:

|  | \- Указатель на интерфейс ЛСК [ILocalCoordinateSystem](ilocalcoordinatesystem.md). |
| --- | --- |
  
Примечание:

1\. Метод позволяет создать новый интерфейс локальной системы координат.

2\. После получения нового интерфейса нужно задать параметры и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |