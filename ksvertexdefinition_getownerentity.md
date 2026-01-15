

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Описание вершины (Интерфейсы ksVertexDefinition,IVertexDefinition) ](ksvertexdefinition.md) > [IVertexDefinition - методы ](ksvertexdefinition_methods.md) GetOwnerEntity - Получить указатель на объект, породивший вершину | Scroll [ [ [ ](ksvertexdefinition_getpoint.md "К следующему разделу")](ksvertexdefinition_methods.md "На уровень выше")](ksvertexdefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksvertexdefinition.md)

Синтаксис Automation:

LPDISPATCH GetOwnerEntity();

Синтаксис COM:

LPENTITY GetOwnerEntity();

Выходные параметры:

| x, y, z | \- координаты вершины. |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс [ksEntity](ksentity.md) или [iEntity](ksentity.md) |  |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |