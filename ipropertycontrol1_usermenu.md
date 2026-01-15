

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl1 ](ipropertycontrol1.md) > [IPropertyControl1 - свойства ](ipropertycontrol1_props.md) UserMenu - Дескриптор пользовательского меню | Scroll [ [ [ ](ipropertycontrol1_metods.md "К следующему разделу")](ipropertycontrol1_props.md "На уровень выше")](ipropertycontrol1_resmodule.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertycontrol1.md)

Тип данных: OLE_HANDLE

Синтаксис Automation:

| UserMenu = iObject.UserMenu | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.UserMenu = UserMenu | Установить свойство ([* ](1.md)) |
| UserMenu = iObject.GetUserMenu() | Получить свойство([**](2.md)) |
| iObject.SetUserMenu (UserMenu) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_UserMenu (&UserMenu) | Получить свойство |
| --- | --- |
| iObject->put_UserMenu (UserMenu) | Установить свойство |
  
Значения свойства:

| Дескриптор пользовательского контекстного меню на элементе управления. |  |
| --- | --- |
  
Примечание:

Если на элементе управления уже было меню, то в случае задания оно заменяется на пользовательское. Дескриптор должен создаваться в библиотеке и быть валидным до конца процесса. Деструктурироваться дескриптор должен на стороне библиотеки по окончанию процесса. После того как меню вывелось и пользователь выбрал какой-то пункт генерируется новое событие - prUserMenuCommand.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |