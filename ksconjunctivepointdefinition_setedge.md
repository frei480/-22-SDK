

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Интерфейсы объекта “Присоединительная точка”ksConjunctivePointDefinition, IConjunctivePointDefinition ](ksconjunctivepointdefinition.md) > [IConjunctivePointDefinition - методы ](ksconjunctivepointdefinition_methods.md) SetEdge - Установить указатель на интерфейс опорного объекта для определения вектора направления | Scroll [ [ [ ](ksconjunctivepointdefinition_setvertex.md "К следующему разделу")](ksconjunctivepointdefinition_methods.md "На уровень выше")](ksconjunctivepointdefinition_getpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksconjunctivepointdefinition.md)

Синтаксис Automation:

VARIANT_BOOL SetEdge (LPDISPATCH Val);

Синтаксис COM:

BOOL SetEdge (LPENTITY Val);

Входные параметры:

| Val | \- Указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md) опорного объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания.

Позволяет задать опорный объект, по которому будет определяться вектор направления. Опорными объектами могут быть:

•грани,

•конструктивные плоскости,

•ребра,

•вспомогательные оси.

Если в качестве опорного объекта выбрана грань или конструктивная плоскость, то вектор будет перпендикулярен опорному объекту. Если в качестве опорного объекта выбрано ребро или вспомогательная ось, то вектор будет параллелен опорному объекту. Чтобы задать конкретное (прямое или обратное) направление вектора относительно опорного объекта, необходимо установить соответствующее значение свойству [Direction](ksconjunctivepointdefinition_direction.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |