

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksMakeEncloseContoursEx - Получить указатель на группу объектов, охватывающих заданную точку | Scroll [ [ [ ](ksdocument2d_ksmovepoint.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_ksmakeenclosecontours.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksMakeEncloseContoursEx](ksmakeenclosecontoursex.md).

Синтаксис Automation:

long ksMakeEncloseContoursEx( long gr,

double x,

double y,

BOOL forHatch );

Входные параметры:

| gr | \- временная группа или 0, если требуются контуры в текущем виде, |
| --- | --- |
| x, y | \- координаты точки внутри охватывающих контуров, |
| forHatch | \- признак создания контура для штриховки. |
  
Возвращаемое значение:

| указатель на временную группу контуров | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- если контуров не нашлось или в случае неудачи. |
  
Примечание:

forHatch == 1 - при cоздании контуров для штриховки используются объекты со стилем основная и утолщенная, объекты других стилей не учитываются.

forHatch == 0 - при cоздании контура с использованием любых стилей линий.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |