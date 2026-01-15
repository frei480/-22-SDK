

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyManager ](ipropertymanager.md) > [IPropertyManager - свойства ](ipropertymanager_props.md) SpecToolbarEx - Пользовательская спецпанель | Scroll [ [ [ ](ipropertymanager_statusmessage.md "К следующему разделу")](ipropertymanager_props.md "На уровень выше")](ipropertymanager_spectoolbar.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertymanager.md)

Тип данных: long.

Синтаксис Automation:

| SpecToolbarEx = Object.SpecToolbarEx | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.SpecToolbarEx = SpecToolbarEx | Установить свойство ([* ](1.md)) |
| SpecToolbarEx = Object.GetSpecToolbarEx() | Получить свойство([**](2.md)) |
| Object.SetSpecToolbarEx( SpecToolbarEx ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SpecToolbarEx( &SpecToolbarEx ) | Получить свойство |
| --- | --- |
| Object.put_SpecToolbarEx( SpecToolbarEx ) | Установить свойство |
  
Примечание:

1\. Данное свойство является расширением свойства [IPropertyManager::SpecToolbar](ipropertymanager_spectoolbar.md).

2\. Свойство позволяет установить или получить идентификатор спецпанели.

Может быть установлен идентификатор из перечисления [SpecPropertyToolBarEnum](specpropertytoolbarenum.md) (предопределенных спецпанелей для панели свойств) либо задан идентификатор ресурса пользовательской спецпанели, уникальный в рамках библиотеки.

3\. Свойство SpecToolbarEx используется совместно со свойством [IPropertyManager::ResModule](ipropertymanager_resmodule.md).

4\. Чтобы описать пользовательскую спецпанель, нужно:

4.1. Объявить уникальный идентификатор спецпанели в h файле

#define ITB_SPEC_TOOLBAR 3000

#define END_OF_RESOURCE_TABLE 0xffff

4.2. В ресурсном файле описать RCDATA панели и пользовательские кнопки

rc2-файл:

ITB_SPEC_TOOLBAR RCDATA

{

1 //pbEnter

2 //pbEsc

3 //pbHelpсправка

20 //пользовательская кнопка

END_OF_RESOURCE_TABLE

}

В примере для пользовательской спецпанели определено 4 кнопки.

1, 2, 3 - предопределенные кнопки из перечисления SpecPropertyToolBarEnum

20 - пользовательская кнопка

//битмап для пользовательской кнопки спецпанели

20 ICON DISCARDABLE "res\\\st_reduc.ico" // CREATE процесса настройки фильтра для выбора объектов отчета

//tips\hint для пользовательской кнопки спецпанели

STRINGTABLE LOADONCALL MOVEABLE DISCARDABLE

BEGIN

20 "Для тестирования пользовательской кнопки\nПользовательская кнопка"

END

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |