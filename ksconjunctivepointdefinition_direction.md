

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Интерфейсы объекта “Присоединительная точка”ksConjunctivePointDefinition, IConjunctivePointDefinition ](ksconjunctivepointdefinition.md) > [IConjunctivePointDefinition - свойства ](ksconjunctivepointdefinition_props.md) Direction - Направление | Scroll [ [ [ ](ksconjunctivepointdefinition_methods.md "К следующему разделу")](ksconjunctivepointdefinition_props.md "На уровень выше")](ksconjunctivepointdefinition_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksconjunctivepointdefinition.md)

Тип данных: BOOL

Синтаксис Automation:

| Direction = iObject.Direction | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Direction = Direction | Установить свойство ([* ](1.md)) |
| Direction = iObject.GetDirection() | Получить свойство ([**](2.md)) |
| iObject.SetDirection (Direction) | Установить свойство ([**](2.md)) |
  
Значения свойства:

| TRUE | \- прямое направление, |
| --- | --- |
| FALSE | \- обратное направление. |
  
Примечание:

Позволяет задать конкретное направление вектора. Направление вектора в присоединительной точке зависит от выбора опорного объекта [SetEdge](ksconjunctivepointdefinition_setedge.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |