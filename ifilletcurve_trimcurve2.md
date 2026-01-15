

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IFilletCurve ](ifilletcurve.md) > [IFilletCurve - свойства ](ifilletcurve_props.md) TrimCurve2 - Усекать кривую 2 | Scroll [ [ [ ](ifilletcurve_methods.md "К следующему разделу")](ifilletcurve_props.md "На уровень выше")](ifilletcurve_trimcurve1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifilletcurve.md)

Тип данных: BOOL

Синтаксис Automation:

| TrimCurve2 = Object.TrimCurve2 | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.TrimCurve2 = TrimCurve2 | Установить свойство ([* ](1.md)) |
| TrimCurve2 = Object.GetTrimCurve2() | Получить свойство ([**](2.md)) |
| Object.SetTrimCurve2( TrimCurve2 ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_TrimCurve2( &TrimCurve2 ) | Получить свойство |
| --- | --- |
| Object.put_TrimCurve2( TrimCurve2 ) | Установить свойство |
  
Свойство позволяет устанавливать и получать признак усечения второй кривой. Если усечение включено, для исходной кривой создается копия, усеченная в точке ее касания с кривой скругления; если отключено, то создается только кривая скругления.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |