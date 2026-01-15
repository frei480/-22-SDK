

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


| [API интерфейсов. Версия 7](applicate.md) > [Константы API версии 7 ](cj1473974.md) ksDirectionTypeEnum - Типы направлений выдавливания | Scroll [ [ [ ](ksdocumentformatenum.md "К следующему разделу")](cj1473974.md "На уровень выше")](ksdimtextformatenum.md "К предыдущему разделу") |
| --- | --- |
  
| dtNormal | 0 | прямое направление (для тонкой стенки - наружу) |
| --- | --- | --- |
| dtReverse | 1 | обратное направление (для тонкой стенки - внутрь) |
| dtBoth | 2 | в обе стороны |
| dtMiddlePlane | 3 | от средней плоскости |
  
Примечание:

1\. При типе направления dtMiddlePlane в методах SetSideParam и GetSideParam параметр depth интерпретируется как общая глубина выдавливания и задается следующим образом:

SetSideParam(TRUE, etBlind, depth, ...)

2\. В API5 соответствует перечислению [Direction_Type](direction_type.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |