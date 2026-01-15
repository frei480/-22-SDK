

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3DParamCurve ](ipoint3dparamcurve.md) > [IPoint3DParamCurve - свойства ](ipoint3dparamcurve_props.md) Offset - Величина смещения | Scroll [ [ [ ](ipoint3dparamcurve_offsettype.md "К следующему разделу")](ipoint3dparamcurve_props.md "На уровень выше")](ipoint3dparamcurve_direction.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3dparamcurve.md)

Тип данных: double

Синтаксис Automation:

| Offset = iObject.Offset; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Offset = Offset; | Установить свойство ([* ](1.md)) |
| Offset = iObject.GetOffset(); | Получить свойство ([**](2.md)) |
| iObject.SetOffset( Offset ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Offset( &Offset ); | Получить свойство |
| --- | --- |
| iObject->put_Offset( Offset ); | Установить свойство |
  
Примечание:

1\. Для типа смещения по параметру U (ksOffsetByU) - свойство 0..100 (величина U в %).

2\. Для типа смещения по длине дуги (ksOffsetByLen) - свойство определяет длину дуги.

3\. Для типа смещения по центральному углу дуги (ksOffsetByAngle) - свойство определяет угол.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |