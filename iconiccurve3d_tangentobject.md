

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IConicCurve3D](iconiccurve3d.md) > [IConicCurve3D - свойства](iconiccurve3d_propers.md) TangentObject - Направляющий объект для начальной и конечной точек | Scroll [ [ [ ](iconiccurve3d_tangentvector.md "К следующему разделу")](iconiccurve3d_propers.md "На уровень выше")](iconiccurve3d_tangentanglereverse.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconiccurve3d.md)

Тип данных: Указатель на интерфейс [IModelObject](imodelobject.md)

Синтаксис Automation:

| TangentObject = Object.TangentObject( BeginPoint ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.TangentObject( BeginPoint ) = TangentObject | Установить свойство ([* ](1.md)) |
| TangentObject = Object.GetTangentObject( BeginPoint ) | Получить свойство ([**](2.md)) |
| Object.SetTangentObject( BeginPoint, TangentObject ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_TangentObject( BeginPoint, &TangentObject ) | Получить свойство |
| --- | --- |
| Object.put_TangentObject( BeginPoint, TangentObject ) | Установить свойство |
  
Входные параметры:

BOOL BeginPoint - TRUE - начальная точка, FALSE - конечная точка.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |