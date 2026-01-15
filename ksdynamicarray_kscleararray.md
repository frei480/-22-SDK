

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


| [API интерфейсов. Версия 5](ag57940.md) > [Динамический массив (Интерфейс ksDynamicArray) ](ksdynamicarray.md) > [ksDynamicArray - методы ](ksdynamicarray_methods.md) ksClearArray - Очистить массив | Scroll [ [ [ ](ksdynamicarray_ksdeletearray.md "К следующему разделу")](ksdynamicarray_methods.md "На уровень выше")](ksdynamicarray_ksaddarrayitem.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdynamicarray.md)

Аналог данного метода при использовании API экспортных функций - [ClearArray](cleararray.md).

Синтаксис Automation:

long ksClearArray();

Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Из массива удаляются все элементы, но сам массив не удаляется.

2\. При удалении пользовательского элемента, автоматические вызывается пользовательская функция удаления элемента, заданная пользователем при создании массива.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |