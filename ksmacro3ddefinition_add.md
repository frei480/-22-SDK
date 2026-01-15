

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Интерфейс макроэлемента (ksMacro3DDefinition, IMacro3DDefinition) ](ksmacro3ddefinition.md) > [IMacro3DDefinition - методы ](ksmacro3ddefinition_methods.md) Add - Добавить объект в состав макроэлемента | Scroll [ [ [ ](ksmacro3ddefinition_clearallobj.md "К следующему разделу")](ksmacro3ddefinition_methods.md "На уровень выше")](ksmacro3ddefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmacro3ddefinition.md)

Синтаксис Automation:

BOOL Add (LPDISPATCH obj);

Синтаксис COM:

BOOL Add (LPUNKNOWN obj);

Входные параметры:

| obj | \- указатель на интерфейс объекта, добавляемого в макроэлемент. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. В качестве входного параметра могут быть переданы следующие интерфейсы:

•[ksFeature](ksfeature.md),

•[ksEntity](ksentity.md),

•[ksPart](kspart.md),

•[ksMateConstraint](ksmateconstraint.md).

2\. Если объект еще не создан в модели, то он создастся после вызова методов [ksEntity::Create](ksentity_create.md) или [ksEntity::Update](ksentity_update.md) макроэлемента. Для существовавших объектов в этом случае будет вызван метод [ksEntity::Update](ksentity_update.md) .

3\. Добавляемый объект должен принадлежать тому же компоненту, что и сам макроэлемент. Он не должен принадлежать другому макроэлементу.

4\. При добавлении тела в макроэлемент в макроэлемент добавляются все операции данного тела на момент создания макроэлемента. Само тело в макроэлемент не добавляется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |