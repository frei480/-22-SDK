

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCSAxesDirectionParam ](ilocalcsaxesdirectionparam.md) > [ILocalCSAxesDirectionParam - методы ](ilocalcsaxesdirectionparam_methods.md) SetDirectingObject - Установить направляющий объект для оси | Scroll [ [ [ ](ilocalcseulerparam.md "К следующему разделу")](ilocalcsaxesdirectionparam_methods.md "На уровень выше")](ilocalcsaxesdirectionparam_rotateaxis.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcsaxesdirectionparam.md)

Синтаксис Automation:

BOOL SetDirectingObject( ksObj3dTypeEnum axis,

LPDISPATCH obj );

Синтаксис Automation:

HRESULT SetDirectingObject( ksObj3dTypeEnum axis,

IModelObject * obj,

VARIANT_BOOL * Result );

Входные параметры:

| obj | \- направляющий объект, |
| --- | --- |
| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md), допустимые значения: \- o3d_axisOX \- o3d_axisOY \- o3d_axisOZ. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Объекты, которые могут определять направление оси: прямолинейные объекты, плоские объекты, цилиндрические и конические поверхности. Также могут быть выбраны произвольные кривые или ребра при условии, что позиция начала ЛСК лежит на этой кривой (ребре).

2\. Можно выбрать направление для двух осей. Третья ось ориентируется, исходя из положения двух выбранных. Менять направление на противоположное можно только у выбранных осей. У оси с автоориентацией смена направления на противоположное недоступна.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |