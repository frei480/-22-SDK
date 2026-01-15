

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Кривые Безье, NURBS, ломаные ](bt1730148.md) ksBezier - Создать кривую Безье | Scroll [ [ [ ](ksdocument2d_ksbezierpoint.md "К следующему разделу")](bt1730148.md "На уровень выше")](ksdocument2d_ksaddpowerform.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [Bezier](bezier.md).

Синтаксис Automation:

long ksBezier (short closed, long style);

Входные параметры:

| closed | \- признак замыкания сплайна: 0 - незамкнутый, 1 - замкнутый, |
| --- | --- |
| style | стиль линии. |
  
[Системные стили линий...](lstyles.md)

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Кривая Безье - составной объект. Объекты [ksDocument2D::ksBezierPoint](ksdocument2d_ksbezierpoint.md), вводимые между методами ksDocument2D::ksBezier и [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), принадлежат кривой. ksDocument2D::ksEndObj возвращает указатель на кривую Безье.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |