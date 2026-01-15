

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Ребро (Интерфейсы ksEdgeDefinition, IEdgeDefinition) ](ksedgedefinition.md) > [IEdgeDefinition - методы ](ksedgedefinition_methods.md) EdgeCollection - Получить указатель на интерфейс массива ребер, стыкующихся с данным ребром | Scroll [ [ [ ](ksedgedefinition_getadjacentface.md "К следующему разделу")](ksedgedefinition_methods.md "На уровень выше")](ksedgedefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksedgedefinition.md)

Синтаксис Automation:

LPDISPATCH EdgeCollection (BOOL begin);

Синтаксис COM:

LPEDGECOLLECTION EdgeCollection (BOOL begin);

Входные параметры:

| begin | \- TRUE - в начале ребра, \- FALSE - в конце ребра. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksEdgeCollection](ksedgecollection.md) или [IEdgeCollection](ksedgecollection.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |