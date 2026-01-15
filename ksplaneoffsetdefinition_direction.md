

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Смещенная плоскость (Интерфейсы ksPlaneOffsetDefinition, IPlaneOffsetDefinition) ](ksplaneoffsetdefinition.md) > [IPlaneOffsetDefinition - свойства ](ksplaneoffsetdefinition_props.md) direction- Направление смещения от базовой плоскости | Scroll [ [ [ ](ksplaneoffsetdefinition_offset.md "К следующему разделу")](ksplaneoffsetdefinition_props.md "На уровень выше")](ksplaneoffsetdefinition_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplaneoffsetdefinition.md)

Тип данных: BOOL

Синтаксис Automation:

| direction = iPlaneOffset.direction | Получить свойство([* ](1.md)) |
| --- | --- |
| iPlaneOffset.direction = direction | Установить свойство ([* ](1.md)) |
| direction = iPlaneOffset.GetDirection() | Получить свойство ([**](2.md)) |
| iPlaneOffset.SetDirection(direction) | Установить свойство ([**](2.md)) |
  
Значения свойства:

| TRUE | \- прямое направление, |
| --- | --- |
| FALSE | \- обратное направление. |
  
Примечание:

Прямое направление совпадает с направлением нормали к базовой плоскости.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |