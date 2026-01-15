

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс ILocalCSAxesDirectionParam ](ilocalcsaxesdirectionparam.md) > [ILocalCSAxesDirectionParam- свойства ](ilocalcsaxesdirectionparam_props.md) AngleByOwnAxis - Угол поворота вокруг собственной оси | Scroll [ [ [ ](ilocalcsaxesdirectionparam_directingobject.md "К следующему разделу")](ilocalcsaxesdirectionparam_props.md "На уровень выше")](ilocalcsaxesdirectionparam_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcsaxesdirectionparam.md)

Синтаксис Automation:

| iObject.AngleByOwnAxis = AngleByOwnAxis( axis ); | Установить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SetAngleByOwnAxis( axis, angle ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->put_AngleByOwnAxis( axis, angle ); | Установить свойство |
| --- | --- |
  
Входные параметры:

| axis | \- тип оси из перечисления [ksObj3dTypeEnum](obj3dtype.md), допустимые значения: \- o3d_axisOX \- o3d_axisOY \- o3d_axisOZ, |
| --- | --- |
| angle | \- угол поворота. |
  
Примечание:

Свойство доступно только для записи.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |