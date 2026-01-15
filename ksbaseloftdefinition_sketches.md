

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Основание — элемент по сечениям (Интерфейсы ksBaseLoftDefinition, IBaseLoftDefinition) ](ksbaseloftdefinition.md) > [IBaseLoftDefinition - методы ](ksbaseloftdefinition_methods.md) Sketches - Получить указатель на интерфейс массива эскизов элемента по сечениям | Scroll [ [ [ ](ksbaseloftdefinition_thinparam.md "К следующему разделу")](ksbaseloftdefinition_methods.md "На уровень выше")](ksbaseloftdefinition_setthinparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbaseloftdefinition.md)

Синтаксис Automation:

LPDISPATCH Sketches();

Синтаксис COM:

LPENTITYCOLLECTION Sketches();

Возвращаемое значение:

|  | \- указатель на интерфейс массива эскизов [ksEntityCollection](ksentitycollection.md) или [IEntityCollection](ksentitycollection.md). |
| --- | --- |
  
Примечания:

1\. В массиве включен контроль, не позволяющий добавить в него нулевой указатель на эскиз.

2\. Эскизы из данного массива используются для построения элемента по сечениям.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |