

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - свойства ](ipart7_props.md) InstanceCount - Количество вставок компонента | Scroll [ [ [ ](ipart7_isbillet.md "К следующему разделу")](ipart7_props.md "На уровень выше")](ipart7_inheritvisible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

[Пример...](partsex_instancecount_example.md)

Тип данных: long

Синтаксис Automation:

| Count = iObject.InstanceCount( iPart7 ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Count = iObject.GetInstanceCount( iPart7 ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_InstanceCount( iPart7, &Count ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| iPart7 | \- указатель на компонент или NULL. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Метод работает для верхнего компонента сборки и для вставок подсборок. Если iPart7 == NULL, то возвращается общее количество компонентов, вставленных в данную подсборку.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |