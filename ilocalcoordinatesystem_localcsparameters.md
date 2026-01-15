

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - свойства ](ilocalcoordinatesystem_props.md) LocalCSParameters - Интерфейс параметров ЛСК | Scroll [ [ [ ](ilocalcoordinatesystem_modelobjecttype.md "К следующему разделу")](ilocalcoordinatesystem_props.md "На уровень выше")](ilocalcoordinatesystem_hidden.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Тип данных: указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| LocalCSParameters = iObject.LocalCSParameters; | Получить свойство ([* ](1.md)) |
| --- | --- |
| LocalCSParameters = iObject.GetLocalCSParameters(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LocalCSParameters( &LocalCSParameters ); | Получить свойство |
| --- | --- |
  
Примечание:

В зависимости от типа [ILocalCoordinateSystem::OrientationType](ilocalcoordinatesystem_orientationtype.md) интерфейс параметров должен приводиться к следующим вариантам:

•ksAxisOrientation - [ILocalCSAxesDirectionParam](ilocalcsaxesdirectionparam.md) – Интерфейс параметров ЛСК для типа ориентации "Направление осей",

•ksEulerCorners - [ILocalCSEulerParam](ilocalcseulerparam.md) – Интерфейс параметров ЛСК для типа ориентации "Система углов Эйлера",

•ksOrientByObject - [ILocalCSOrientByObjectParam](ilocalcsorientbyobjectparam.md) – Интерфейс параметров ЛСК для типа ориентации "По объекту".

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |