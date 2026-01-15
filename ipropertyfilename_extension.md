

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyFileName ](ipropertyfilename.md) > [IPropertyFileName - свойства ](ipropertyfilename_props.md) Extension - Расширение имени файла | Scroll [ [ [ ](ipropertyfilename_filter.md "К следующему разделу")](ipropertyfilename_props.md "На уровень выше")](ipropertyfilename_defaultvalue.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertyfilename.md)

Тип данных: BSTR (строка).

Синтаксис Automation:

| Extension = iObject.Extension | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.Extension = Extension | Установить свойство ([* ](1.md)) |
| Extension = iObject.GetExtension() | Получить свойство([**](2.md)) |
| iObject.SetExtension (Extension) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Extension (&Extension) | Получить свойство |
| --- | --- |
| iObject->put_Extension (Extension) | Установить свойство |
  
Примечание:

1\. Свойство позволяет получить/задать расширение имени файла для диалога открытия файла, используемое по умолчанию.

2\. Если пользователь при задании имени файла не укажет расширение, автоматически для открытия будут предлагаться файлы с заданным расширением имени.

3\. Если присвоить свойству значение NULL, то расширение файлов должно задаваться пользователем явно.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |