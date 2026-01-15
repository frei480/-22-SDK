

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyLibExplorer ](ipropertylibexplorer.md) > [IPropertyLibExplorer - свойства ](ipropertylibexplorer_props.md) FileValue - Признак - выбранный узел является файлом | Scroll [ [ [ ](ipropertylibexplorer_rootname.md "К следующему разделу")](ipropertylibexplorer_props.md "На уровень выше")](ipropertylibexplorer_filename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylibexplorer.md)

Тип данных: BOOL.

Значения свойства:

| TRUE | \- выбранный узел является файлом, |
| --- | --- |
| FALSE | \- выбранный узел не является файлом. |
  
Синтаксис Automation:

| FileValue = iObject.FileValue | Получить свойство ([* ](1.md)) |
| --- | --- |
| FileValue = iObject.GetFileValue( ) | Получить свойство([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FileValue ( &FileValue ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В дереве библиотеки документов могут быть папки и файлы. Путь к выбранному элементу можно получить, используя свойство [IPropertyControl::Value](ipropertycontrol_value.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |