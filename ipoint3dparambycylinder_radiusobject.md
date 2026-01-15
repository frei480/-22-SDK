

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3DParamByCylinder ](ipoint3dparambycylinder.md) > [IPoint3DParamByCylinder - свойства ](ipoint3dparambycylinder_props.md) RadiusObject - Объект радиуса | Scroll [ [ [ ](ipoint3dparambycylinder_z.md "К следующему разделу")](ipoint3dparambycylinder_props.md "На уровень выше")](ipoint3dparambycylinder_r.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3dparambycylinder.md)

Тип данных: указатель на интерфейс объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| RadiusObject = Object.RadiusObject | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.RadiusObject = RadiusObject | Установить свойство ([* ](1.md)) |
| RadiusObject = Object.GetRadiusObject() | Получить свойство ([**](2.md)) |
| Object.SetRadiusObject( RadiusObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_RadiusObject( &RadiusObject ) | Получить свойство |
| --- | --- |
| Object.put_RadiusObject( RadiusObject ) | Установить свойство |
  
Свойство позволяет устанавливать и получать объект, задающий радиус. Таким объектом может являться ребро или контур в эскизе, имеющий форму окружности или дуги окружности; кривая - окружность или дуга; цилиндрическая или сферическая грань.

Примечание:

Если задан объект, определяющий радиус, координата R недоступна для изменения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |