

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


| » Нет разделов более высокого уровня « Пример изменения порядка NURBS | Scroll |
| --- | --- |
  
Изменить порядок NURBS кривой на 4.

nurbs.Degree = 4 нужно устанавливать не раньше, чем в NURBS кривую добавятся 4 точки.

nurbs = nurbses.Add()

nurbs.Style = kompas6_constants.ksCSNormal

nurbs.Closed = False

#nurbs.Degree = 4

nurbs.AddPoint(0, 49.7220581829, 124.864112265, 1.0)

nurbs.AddPoint(1, 79.97915965, 161.394027451, 1.0)

nurbs.AddPoint(2, 110.974239202, 124.864112265, 1.0)

nurbs.AddPoint(3, 173.702376389, 181.688424777, 1.0)

nurbs.Degree = 4

nurbs.Update()

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |