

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Интерфейс макроэлемента (ksMacro3DDefinition, IMacro3DDefinition) ](ksmacro3ddefinition.md) > [IMacro3DDefinition - свойства ](ksmacro3ddefinition_props.md) StaffVisible - Управление видимостью состава | Scroll [ [ [ ](ksmacro3ddefinition_methods.md "К следующему разделу")](ksmacro3ddefinition_props.md "На уровень выше")](ksmacro3ddefinition_propertyobjecteditable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmacro3ddefinition.md)

Тип данных: BOOL

Синтаксис Automation:

| staffVisible = iObject.StaffVisible | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.StaffVisible = staffVisible | Установить свойство([* ](1.md)) |
| staffVisible = iObject.GetStaffVisible() | Получить свойство ([**](2.md)) |
| iObject.SetStaffVisible (staffVisible) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| staffVisible = iObject->GetStaffVisible() | Получить свойство |
| --- | --- |
| iObject->SetStaffVisible (&StaffVisible) | Установить свойство |
  
Значение свойства:

| TRUE | \- состав объекта можно посмотреть в Дереве построения, |
| --- | --- |
| FALSE | \- состав недоступен для просмотра. |
  
Примечание:

Свойство позволяет управлять видимостью состава макроэлемента.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |