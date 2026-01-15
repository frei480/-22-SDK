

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksSetMacroPlacement - Установить точку привязки и угол поворота - систему координат макроэлемента | Scroll [ [ [ ](ksdocument2d_kssetmacroplacementex.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_kssetmacroparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [SetMacroPlacement](setmacroplacement.md).

Синтаксис Automation:

long ksSetMacroPlacement (long macro,

double x,

double y,

double angl,

long relativ);

Входные параметры:

| macro | \- указатель на макроэлемент (0 - редактируемый макроэлемент), |
| --- | --- |
| x, y | \- координаты точки привязки, |
| angl | \- угол поворота от оси OX против часовой стрелки (в градусах), |
| relativ | признак системы координат: 1 - x, y, angl показывают смещение относительно СК редактируемого макроэлемента, 0 - абсолютные значения x, y, angl в СК вида. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также:

1\. Методы [ksDocument2D::ksGetMacroPlacement](ksdocument2d_ksgetmacroplacement.md), [ksDocument2D::ksSetMacroPlacementEx](ksdocument2d_kssetmacroplacementex.md)

2\. [Рекомендации по обеспечению корректного редактирования библиотекой макроэлементов, геометрия которых зеркально отражена относительно исходного ее построения...](mirrored_macro.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |