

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyManager ](ipropertymanager.md) > [IPropertyManager - методы ](ipropertymanager_methods.md) SetSetupMenuCommandState - Установить состояние команды меню настроек процесса | Scroll [ [ [ ](ipropertymanager_showtabs.md "К следующему разделу")](ipropertymanager_methods.md "На уровень выше")](ipropertymanager_seticon.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymanager.md)

Синтаксис Automation:

BOOL SetSetupMenuCommandState( long Command, BOOL Visible, BOOL Enable, BOOL Checked );

Синтаксис COM:

HRESULT SetSetupMenuCommandState( long Command, BOOL Visible, BOOL Enable, BOOL Checked, BOOL * Result );

Возвращаемое значение:

| TRUE | \- успешное завершение, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Command | \- идентификатор команды, |
| --- | --- |
| Visible | \- видимость, |
| Enable | \- доступность, |
| Checked | \- признак выбора. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |