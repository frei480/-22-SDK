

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) Интерфейс операции вычитания компонентов (ksMoldCavityDefinition, IMoldCavityDefinition) | Scroll [ [ [ ](ksmoldcavitydefinition_props.md "К следующему разделу")](nt_surface.md "На уровень выше")](ksloftsurfacedefinition_sketches.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс операции вычитания компонентов.

| ksMoldCavityDefinition | \- интерфейс Automation |
| --- | --- |
| IMoldCavityDefinition | \- интерфейс COM |
  
Примечания.

1\. Позволяет создать полость, имеющую форму другой детали.

2\. Операция доступна в режиме редактирования детали в контексте сборки.

3\. Для входа в режим редактирования детали в контексте сборки используется функция [ksPart::BeginEdit](kspart_beginedit.md).

4\. В операции вычитания могут участвовать только детали. Вычесть из детали подсборку невозможно.

5\. Если необходимо, чтобы размеры создаваемой полости отличались от размеров вычитаемой детали, нужно задать коэффициент масштабирования в процентах [scale](ksmoldcavitydefinition_scale.md).

6\. Данный интерфейс можно получить, используя метод интерфейса элемента модели [ksEntity::GetDefinition](ksentity_getdefinition.md) или [IEntity::GetDefinition](ksentity_getdefinition.md).

Подразделы:

[ksMoldCavityDefinition - свойства ](ksmoldcavitydefinition_props.md)

[ksMoldCavityDefinition - методы ](ksmoldcavitydefinition_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |