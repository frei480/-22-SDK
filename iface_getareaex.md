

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IFace ](iface.md) > [IFace - методы ](iface_methods.md) GetAreaEx - Получить площадь грани | Scroll [ [ [ ](iface_getconeparam.md "К следующему разделу")](iface_methods.md "На уровень выше")](iface_getarea.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iface.md)

Синтаксис Automation:

double GetAreaEx( ksLengthUnitsEnum Unit, double AngleTolerance );

Синтаксис COM:

HRESULT GetAreaEx( ksLengthUnitsEnum Unit, double AngleTolerance, double * Result );

Входные параметры:

| Unit | \- единицы измерения длины из перечисления [ksLengthUnitsEnum](kslengthunitsenum.md), |
| --- | --- |
| AngleTolerance | \- ограничение углового отклонения при аппроксимации оболочки треугольными пластинами. |
  
Компас Версия v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |