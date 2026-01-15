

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - свойства ](kspart_props.md) standardComponent - Признак стандартного компонента | Scroll [ [ [ ](kspart_usecolor.md "К следующему разделу")](kspart_props.md "На уровень выше")](kspart_propertyobjecteditable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- компонент стандартный, |
| --- | --- |
| FALSE | \- компонент нестандартный. |
  
Синтаксис Automation:

| standardComponent = iPart.standardComponent | Получить свойство ([* ](1.md)) |
| --- | --- |
| iPart.standardComponent = standardComponent | Установить свойство ([* ](1.md)) |
| standardComponent = iPart.GetStandardComponent() | Получить свойство ([**](2.md)) |
| iPart.SetStandardComponent(standardComponent) | Установить свойство ([**](2.md)) |
  
Примечание:

Стандартный компонент не имеет Дерева построения и редактируется только через прикладную библиотеку (если он был создан библиотекой, и в нем сохранены имя библиотеки и номер команды редактирования методом [SetUserParam](kspart_setuserparam.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |