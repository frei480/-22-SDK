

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - свойства ](ipart7_props.md) FileName - Имя файла компонента | Scroll [ [ [ ](ipart7_fixed.md "К следующему разделу")](ipart7_props.md "На уровень выше")](ipart7_dummyfilename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Тип данных: строка

Синтаксис Automation:

| FileName = iObject.FileName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.FileName = FileName | Установить свойство ([* ](1.md)) |
| FileName = iObject.GetFileName() | Получить свойство ([**](2.md)) |
| iObject.SetFileName ( FileName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FileName ( &FileName) | Получить свойство |
| --- | --- |
| iObject->put_FileName ( FileName) | Установить свойство |
  
Примечание:

1\. Имя файла можно установить только у компонента, вставленного в сборку.

2\. Свойство вступает в силу после вызова метода [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |