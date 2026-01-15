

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Массив объектов модели(Интерфейсы ksEntityCollection и IEntityCollection) ](ksentitycollection.md) > [ksEntityCollection - методы ](ksentitycollection_methods.md) SelectByPoint - Исключить из массива все объекты, не содержащие точку с заданными координатами | Scroll [ [ [ ](bw1897880.md "К следующему разделу")](ksentitycollection_methods.md "На уровень выше")](ksentitycollection_setbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentitycollection.md)

Синтаксис Automation:

BOOL SelectByPoint (double x,

double y,

double z);

Синтаксис COM:

BOOL SelectByPoint (double x,

double y,

double z);

Входные параметры:

| x, y, z | \- координаты точки, |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

После выполнения этой функции в массиве останутся только те объекты, которые содержат указанную точку (проходят через нее).

Данная функция временно не работает для формообразующих элементов (элементов выдавливания, вращения, по сечениям).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |