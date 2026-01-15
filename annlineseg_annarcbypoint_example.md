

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


| » Нет разделов более высокого уровня « AnnLineSeg, AnnArcByPoint - Пример использования | Scroll |
| --- | --- |
  
//аннотационные отрезок и дуга

//аннотационный отрезок c большими стрелками изнутри (7мм)

reference p = AnnLineSeg(10, 10, 20,20, 6, 6, 1);

Message("аннотационный отрезок");

//трансформируем объект

Mtr(-10,-10,0, 2);

TransformObj(p);

DeleteMtr();

Message("удалим");

DeleteObj(p);

//аннотационная дуга c большими стрелками изнутри (7мм)

reference p = AnnArcByPoint (30, 40, 20, 30, 20, 50, 40, -1, 6, 6, 1);

Message ("аннотационная дуга");

//трансформируем объект

Mtr (-10,-10,0, 2);

TransformObj (p);

DeleteMtr ();

Message ("удалим");

DeleteObj (p);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |