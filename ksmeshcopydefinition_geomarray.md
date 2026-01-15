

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования ](int_copy.md) > [Копия элементов детали по параллелограммной сетке( Интерфейсы ksMeshCopyDefinition и ICopyMeshDefinition) ](ksmeshcopydefinition.md) > [ICopyMeshDefinition - свойства ](ksmeshcopydefinition_props.md) geomArray - Признак использования геометрического копирования | Scroll [ [ [ ](ksmeshcopydefinition_insideflag.md "К следующему разделу")](ksmeshcopydefinition_props.md "На уровень выше")](ksmeshcopydefinition_factor2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmeshcopydefinition.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- использовать геометрическое копирование. Содержимое операций-источников (грани, ребра) копируется без пересчета. В простых случаях операция ускоряется, но возможны ошибки при копировании скруглений и фасок на криволинейных поверхностях, |
| --- | --- |
| FALSE | \- при копировании все операции-источники строятся заново, т.е. производится полноценный расчет. |
  
Синтаксис Automation:

| geomArray = ICopyMeshDefinition.geomArray | Получить свойство([* ](1.md)) |
| --- | --- |
| ICopyMeshDefinition.geomArray = geomArray | Установить свойство ([* ](1.md)) |
| geomArray = ICopyMeshDefinition.GetGeomArray() | Получить свойство ([**](2.md)) |
| ICopyMeshDefinition.SetGeomArray( geomArray) | Установить свойство ([**](2.md)) |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |