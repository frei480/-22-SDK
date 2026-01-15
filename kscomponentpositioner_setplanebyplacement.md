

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс управления положением компонентов в сборке (Интерфейсы ksComponentPositioner, IComponentPositioner) ](kscomponentpositioner.md) > [IComponentPositioner - методы ](kscomponentpositioner_methods.md) SetPlaneByPlacement - Задать плоскость по системе координат | Scroll [ [ [ ](kscomponentpositioner_setplanebypoints.md "К следующему разделу")](kscomponentpositioner_methods.md "На уровень выше")](kscomponentpositioner_setplane.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscomponentpositioner.md)

Синтаксис Automation:

BOOL SetPlaneByPlacement (ksPlacement * plane);

Синтаксис COM:

BOOL SetPlaneByPlacement (LPPLACEMENT plane);

Входные параметры:

| plane | \- указатель на интерфейс [ksPlacement](ksplacement.md) или [IPlacement](ksplacement.md) системы координат, задающей плоскость. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Система координат, задающая плоскость, должна быть определена относительно сборки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |