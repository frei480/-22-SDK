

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyLibExplorer ](ipropertylibexplorer.md) > [IPropertyLibExplorer - свойства ](ipropertylibexplorer_props.md) RootName - Имя верхнего узла дерева | Scroll [ [ [ ](ipropertylist.md "К следующему разделу")](ipropertylibexplorer_props.md "На уровень выше")](ipropertylibexplorer_filevalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylibexplorer.md)

Тип данных: BSTR.

Синтаксис Automation:

| RootName = iObject.RootName | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.RootName = RootName | Установить свойство ([* ](1.md)) |
| FileName = iObject.GetRootName( ) | Получить свойство([**](2.md)) |
| iObject.SetRootName (RootName) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_RootName ( &RootName ) | Получить свойство |
| --- | --- |
| iObject->put_RootName (RootName) | Установить свойство |
  
Примечание:

1\. Имя верхнего узла дерева внутренней структуры библиотеки документов. После вызова установки полного пути к библиотеке документов [IPropertyLibExplorer::FileName](ipropertylibexplorer_filename.md) считывается как ее имя.

2\. Задать значение свойства можно только до запуска процесса.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |