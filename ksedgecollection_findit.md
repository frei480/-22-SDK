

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Трехмерное тело ](ca1747705.md) > [Интерфейсы, получаемые от ksFaceDefinition ](ca1747810.md) > [Массив ребер (Интерфейсы ksEdgeCollection, IEdgeCollection) ](ksedgecollection.md) > [IEdgeCollection - методы ](ksedgecollection_methods.md) FindIt - Получить индекс элемента в массиве | Scroll [ [ [ ](ksedgecollection_first.md "К следующему разделу")](ksedgecollection_methods.md "На уровень выше")](ksedgecollection_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksedgecollection.md)

Синтаксис Automation:

long FindIt(LPDISPATCH entity);

Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| -1 | \- если элемент не найден. |
  
Синтаксис COM:

unsigned long FindIt (LPEDGEDEFINITION entity);

Входные параметры:

| entity | \- указатель на интерфейс компонента [ksEdgeDefinition](ksedgedefinition.md) или [IEdgeDefinition](ksedgedefinition.md). |
| --- | --- |
  
Возвращаемое значение:

| индекс элемента | \- если элемент найден в массиве, |
| --- | --- |
| SYS_MAX_UINT | \- если элемент не найден. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |