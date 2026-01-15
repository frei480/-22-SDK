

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - свойства ](ilocalcoordinatesystem_props.md) Current - Состояние ЛСК - текущая/нетекущая | Scroll [ [ [ ](ilocalcoordinatesystem_defaultobject.md "К следующему разделу")](ilocalcoordinatesystem_props.md "На уровень выше")](ilocalcoordinatesystem_associationobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Тип данных: BOOL

Синтаксис Automation:

| Current = iObject.Current; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Current = Current; | Установить свойство ([* ](1.md)) |
| Current = iObject.GetCurrent(); | Получить свойство ([**](2.md)) |
| iObject.SetCurrent( Current ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Current( &Current ); | Получить свойство |
| --- | --- |
| iObject->put_Current( Current ); | Установить свойство |
  
Примечание:

По умолчанию ЛСК создаётся текущей. Чтобы ЛСК создалась нетекущей, нужно установить свойство iObject.Current = FALSE.

См. также [ILocalCoordinateSystems::SetCurrent](ilocalcoordinatesystems_setcurrent.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |