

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Кривые Безье, NURBS, ломаные ](bt1730148.md) ksPolyline - Создать ломаную линию | Scroll [ [ [ ](bt1756228.md "К следующему разделу")](bt1730148.md "На уровень выше")](ksdocument2d_ksnurbspoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksPolyline](kspolyline.md).

Синтаксис Automation:

long ksPolyline (long style);

Входной параметр:

| style | \- стиль линии. |
| --- | --- |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| указатель на ломаную линию | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Ломаная линия - составной объект. Объекты [ksDocument2D::ksPoint](ksdocument2d_kspoint.md), вводимые между методами [ksDocument2D::ksPolyline](ksdocument2d_kspolyline.md) и [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), принадлежат ломаной линии. ksDocument2D::ksEndObj возвращает указатель на ломаную линию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |