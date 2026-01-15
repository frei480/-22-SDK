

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Массив циклов грани (Интерфейсы ksLoopCollection, ILoopCollection) ](ksloopcollection.md) > [ILoopCollection - методы ](ksloopcollection_methods.md) GetByIndex - Получить указатель на интерфейс объекта в массиве по индексу | Scroll [ [ [ ](ksloopcollection_getcount.md "К следующему разделу")](ksloopcollection_methods.md "На уровень выше")](ksloopcollection_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksloopcollection.md)

Синтаксис Automation:

LPDISPATCH GetByIndex (long index);

Синтаксис COM:

LPLOOP GetByIndex (long index);

Входной параметр:

| index | \- номер объекта в массиве. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksLoop](ksloop.md) или [ILoop](ksloop.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |