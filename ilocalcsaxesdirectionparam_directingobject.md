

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCSAxesDirectionParam ](ilocalcsaxesdirectionparam.md) > [ILocalCSAxesDirectionParam- свойства ](ilocalcsaxesdirectionparam_props.md) DirectingObject - Направляющий объект для оси | Scroll [ [ [ ](ilocalcsaxesdirectionparam_leadaxis.md "К следующему разделу")](ilocalcsaxesdirectionparam_props.md "На уровень выше")](ilocalcsaxesdirectionparam_anglebyownaxis.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcsaxesdirectionparam.md)

Тип данных: указатель на интерфейс модельного объекта [IModelObject](imodelobject.md)

Синтаксис Automation:

| DirectingObject = iObject.DirectingObject( axis ); | Получить свойство ([* ](1.md)) |
| --- | --- |
| DirectingObject = iObject.GetDirectingObject( axis ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_DirectingObject( axis, &DirectingObject ); | Получить свойство |
| --- | --- |
  
Входные параметры:

| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md), допустимые значения: \- o3d_axisOX \- o3d_axisOY \- o3d_axisOZ. |
| --- | --- |
  
Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |