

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) DeleteObject - Удалить объект: деталь, операцию, сопряжение | Scroll [ [ [ ](ksdocument3d_entitycollection.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_defaultplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL DeleteObject (LPDISPATCH obj);

Синтаксис COM:

BOOL DeleteObject (LPUNKNOWN obj);

Входной параметр:

| obj | \- указатель на интерфейс IDispatch или IUnknown удаляемого объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечания:

1\. Удалить можно любой трехмерный объект.

2\. Если в качестве входного параметра переданы:

•поверхность [ksFaceDefinition](ksfacedefinition.md),

•ребро [ksEdgeDefinition](ksedgedefinition.md),

•вершина [ksVertexDefinition](ksvertexdefinition.md),

то будет удален весь формообразующий элемент, которому принадлежит удаляемый объект.

3\. Если в качестве входного параметра передано описание объекта, полученное методом [ksEntity::GetDefinition](ksentity_getdefinition.md), то после удаления недопустимо использование интерфейса описания удаленного объекта, породившего его интерфейса [ksEntity](ksentity.md) и других интерфейсов удаленного объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |