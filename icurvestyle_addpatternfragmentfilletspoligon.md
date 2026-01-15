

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со стилями ](be1729661.md) > [Интерфейс ICurveStyle ](icurvestyle.md) > [ICurveStyle - методы ](icurvestyle_methods.md) AddPatternFragmentFilletsPoligon - Добавить заливку, ограниченную ломаной, заданной полигоном точек | Scroll [ [ [ ](icurvestyle_clearpatterns.md "К следующему разделу")](icurvestyle_methods.md "На уровень выше")](icurvestyle_addpatternfragmentpoligon.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icurvestyle.md)

Синтаксис Automation:

BOOL AddPatternFragmentFilletsPoligon( long PatternIndex, VARIANT Points );

Синтаксис COM:

HRESULT AddPatternFragmentFilletsPoligon( long PatternIndex, VARIANT Points, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| PatternIndex | \- индекс параметров, |
| --- | --- |
| Points | \- безопасный массив 2D точек SAFEARRAY VT_ARRAY | VT_R8, задающих полигон границы заливки. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |