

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Массив объектов модели(Интерфейсы ksEntityCollection и IEntityCollection) ](ksentitycollection.md) > [ksEntityCollection - методы ](ksentitycollection_methods.md) Refresh - Обновить массив интерфейсов объектов трехмерной модели (осей, плоскостей и т.п.) | Scroll [ [ [ ](ksentitycollection_setbyindex.md "К следующему разделу")](ksentitycollection_methods.md "На уровень выше")](ksentitycollection_prev.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentitycollection.md)

Синтаксис Automation:

BOOL Refresh();

Синтаксис COM:

BOOL Refresh();

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

После вызова данной функции возникает полное соответствие массива в памяти с массивом точек ребра (поверхности) и удаляются все предыдущие изменения в массиве.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |