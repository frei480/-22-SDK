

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBuildingAxes ](ibuildingaxes.md) > [IBuildingAxes - свойства ](ibuildingaxes_props.md) BuildingAxis - Ось, заданная по индексу, ссылке или имени | Scroll [ [ [ ](ibuildingaxes_methods.md "К следующему разделу")](ibuildingaxes_props.md "На уровень выше")](ibuildingaxes_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibuildingaxes.md)

Тип данных: указатель на интерфейс оси [IBuildingAxis](ibuildingaxis.md)

Синтаксис Automation:

| Axis = iObject.BuildingAxis(index) | Получить свойство([* ](1.md)) |
| --- | --- |
| Axis = iObject.GetBuildingAxis(index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_BuildingAxis(index, &Axis) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | Индекс. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса могут использоваться следующие типы:

•Индекс объекта в коллекции,

•Ссылка на объект (reference),

•Строковое значение текста строительной оси [IBuildingAxis::Text](ibuildingaxis_text.md).

Пример:

axis = iBuildingAxes.BuildingAxis("A1")

где "А1" - текст оси

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |