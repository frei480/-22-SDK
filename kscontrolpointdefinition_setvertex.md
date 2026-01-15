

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Интерфейсы объекта “Контрольная точка” - ksControlPointDefinition, IControlPointDefinition ](kscontrolpointdefinition.md) > [IControlPointDefinition - методы ](kscontrolpointdefinition_methods.md) SetVertex - Установить указатель на интерфейс опорной вершины | Scroll [ [ [ ](ksconjunctivepointdefinition.md "К следующему разделу")](kscontrolpointdefinition_methods.md "На уровень выше")](kscontrolpointdefinition_getvertex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscontrolpointdefinition.md)

Синтаксис Automation:

VARIANT_BOOL SetVertex (LPDISPATCH Val);

Синтаксис COM:

BOOL SetVertex (LPENTITY Val);

Входной параметр:

| Val | \- указатель на интерфейс опорной вершины [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Позволяет задать опорную вершину, на которой будет построена контрольная точка. Опорной вершиной может быть объект "вершина" (тип o3d_vertex).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |